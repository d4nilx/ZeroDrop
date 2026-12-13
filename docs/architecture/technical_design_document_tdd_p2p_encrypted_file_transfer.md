# Technical Design Document (TDD): [ZeroDrop]

* **Status:** Draft
* **Author:** Daniil Zhdanov / d4nilx
* **Technology stack:** C# (.NET 10), POSIX/BSD sockets, `System.Security.Cryptography`, `Spectre.Console`, xUnit
* **Repository:** [GitHub repository link]

---

## 1. Overview and Goals

### 1.1. Problem and Objective

Build a cross-platform CLI utility for direct peer-to-peer file transfer without cloud storage, accounts, or centralized servers. Transfers should be protected by layered encryption (standard AEAD plus a custom obfuscation/shuffling layer), with encryption keys securely erased from memory when a session ends.

### 1.2. Goals

* Discover peers directly on a local network using a one-time passphrase without transmitting the passphrase in plaintext.
* Establish a secure key exchange (ECDH X25519) protected against MITM attacks.
* Stream large files ($>10\text{ GB}$) with constant RAM usage ($<50\text{ MB}$).
* Use layered encryption: an inner `ChaCha20-Poly1305` layer and an outer custom ARX/Shuffle layer.
* Physically clear sensitive memory buffers (`ZeroMemory`) after successful completion or an unexpected disconnect.

### 1.3. MVP Non-Goals

*What we intentionally will not build in the first version, to keep the scope manageable:*

* A graphical user interface (GUI) or mobile clients.
* Transferring entire directories without first archiving them.
* Resuming a file after a complete network disconnect (resume support is deferred to v2.0).

---

## 2. System Requirements

### 2.1. Functional Requirements (FR)

* **FR-1:** The `send <file_path>` command generates a one-time passphrase (for example, `7-amber-falcon`) and waits for a receiver to connect.
* **FR-2:** The `receive <passphrase>` command discovers the sender, completes the cryptographic handshake, and asks the user to confirm saving the file (name and size).
* **FR-3:** If even one character of the passphrase is incorrect, the connection is terminated before data transfer begins.
* **FR-4:** After the transfer, the system automatically verifies the file's final checksum (`SHA-256`).

### 2.2. Non-Functional Requirements (NFR)

* **NFR-1 (Memory):** RAM usage does not depend on file size (the chunk size is fixed at $64\text{ KB}$).
* **NFR-2 (Memory Security):** Encryption keys are never stored in `string` objects (immutable heap objects). Only `byte[]` or `Span<byte>` are used, and they are explicitly cleared.
* **NFR-3 (Performance):** Encryption and transfer speed over the loopback interface must be at least $300\text{ MB/s}$.

---

## 3. High-Level Architecture

> In an enterprise design, this section would usually include a component diagram (Mermaid or C4) to show how business logic is isolated from infrastructure.

```text
+---------------------------------------------------------------+
|                        PhantomDrop.CLI                        |
|       (Argument parsing, TUI progress, user input)            |
+-------------------------------+-------------------------------+
                                |
                                v
+---------------------------------------------------------------+
|                       PhantomDrop.Core                        |
|  +------------------------+  +-----------------------------+  |
|  |   SessionOrchestrator  |  |      CascadeCipherEngine    |  |
|  |   (State Machine)      |  | (ChaCha20 + Custom ARX/Perm)|  |
|  +-----------+------------+  +--------------+--------------+  |
|              |                              |                 |
|              v                              v                 |
|  +---------------------------------------------------------+  |
|  |               IPeerTransport (Abstraction)              |  |
|  +----------------------------+----------------------------+  |
+-------------------------------|-------------------------------+
                                |
          +---------------------+---------------------+
          | (v1.0: LAN)                               | (v2.0: WAN)
          v                                           v
+-------------------+                       +-------------------+
| UdpDiscovery +    |                       | BlindRelay /      |
| DirectTcpStream   |                       | UdpHolePunching   |
+-------------------+                       +-------------------+
```

### Solution Module Breakdown (`PhantomDrop.sln`)

1. **`PhantomDrop.Core`** — a clean library with no console dependencies. Contains the frame protocol, session state machine, and cryptography.
2. **`PhantomDrop.CLI`** — a thin client layer built with `Spectre.Console`.
3. **`PhantomDrop.Tests`** — unit and integration tests (covering cascade encryption, malformed packets, and incorrect passphrases).

---

## 4. Low-Level Design

### 4.1. Peer Discovery

* The sender opens a TCP listener on an available port $P_{\text{tcp}}$ and broadcasts a UDP beacon to port `45890` every $1000\text{ ms}$.
* **UDP beacon structure (42 bytes):**
  * `MagicBytes` (4 bytes): `0x50, 0x44, 0x52, 0x50` ("PDRP")
  * `ProtocolVersion` (1 byte): `0x01`
  * `PassphraseHash` (32 bytes): $\text{SHA-256}(\text{Passphrase})$
  * `TcpPort` (2 bytes, big-endian): port to connect to
  * `Reserved` (3 bytes): set to zero

### 4.2. Cryptographic Protocol and Key Derivation

1. Both parties generate an ephemeral **X25519** key pair: $(pk_A, sk_A)$ and $(pk_B, sk_B)$.
2. After establishing a TCP connection, the parties exchange public keys $pk_A$ and $pk_B$ and compute a shared secret:
   $$S = \text{X25519}(sk_A, pk_B) = \text{X25519}(sk_B, pk_A)$$
3. **HKDF-SHA256** (using $\text{Argon2id}(\text{Passphrase})$ as the `salt`) derives three independent 256-bit keys:
   * $K_{\text{auth}}$ — key for mutual passphrase verification.
   * $K_{\text{base}}$ — key for the inner standard encryption layer (`ChaCha20-Poly1305`).
   * $K_{\text{custom}}$ — key for the outer custom obfuscation layer.
4. **Authentication:** The client and server exchange the tags $\text{HMAC-SHA256}(K_{\text{auth}}, \text{"CLIENT\_HELLO"})$ and $\text{HMAC-SHA256}(K_{\text{auth}}, \text{"SERVER\_HELLO"})$.

### 4.3. Chunk Encryption (64 KB)

Each block of plaintext file data $M_i$ (where $i$ is the chunk index) undergoes two transformations before it is sent over the socket:

1. **Layer 1 (AEAD):**
   $$C_i = \text{ChaCha20Poly1305\_Encrypt}(K_{\text{base}}, \text{Nonce}_i, M_i, \text{AAD}_i)$$
   *The nonce $\text{Nonce}_i$ is derived from the 64-bit counter $i$, preventing nonce reuse and changes to chunk order.*
2. **Layer 2 (Custom obfuscator using $K_{\text{custom}}$):**
   * Deterministic byte permutation (Fisher-Yates shuffle seeded from $K_{\text{custom}} \oplus i$).
   * Pointwise application of an ARX (Add-Rotate-XOR) mask.
   * Addition of random padding with a length $L_{\text{pad}} \in [16, 256]$ bytes.

### 4.4. Binary Frame Format (Wire Protocol)

```text
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
++-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                        Payload Length                         |
++-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  Frame Type   |                 Chunk Index                   |
+-+-+-+-+-+-+-+-+                                               +
|                        (64-bit UInt)                          |
++-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|           Encrypted Payload + Poly1305 Tag + Padding          |
|                             ...                               |
++-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

* **Frame types (`Frame Type`):** `0x01` Handshake, `0x02` FileMetadata, `0x03` DataChunk, `0x04` FinalChunk, `0xFF` Abort/Error.

---

## 5. Threat Model and Error Handling

> This section is especially useful in technical interviews because it shows that you have considered failure scenarios in advance.

| Risk / Failure Scenario | System Response |
| :--- | :--- |
| **An attacker on the same Wi-Fi network intercepts traffic** | They see only random-looking bytes of varying lengths. Without the passphrase, they cannot pass HMAC verification or obtain $K_{\text{base}}$ and $K_{\text{custom}}$. |
| **Brute-force passphrase guessing** | After 3 failed handshake attempts, the sender automatically closes the session, clears keys from RAM, and generates a new passphrase. |
| **Network disconnect at 80% of the transfer** | The receiver writes data to a temporary `.part` file. If the socket disconnects or a Poly1305 tag check fails, the `.part` file is immediately deleted and keys are cleared in a `finally` block. |
| **Key exposure through a memory dump** | All key buffers and intermediate decrypted chunks are cleared by calling `CryptographicOperations.ZeroMemory()`. |

---

## 6. Verification Plan

* **Unit tests (`PhantomDrop.Tests`):**
  * Verify that the custom ARX/Shuffle layer is symmetric (`Decode(Encode(data, K2)) == data`).
  * Test that modifying one bit in an encrypted frame throws `AuthenticationTagMismatchException`.
  * Test an incorrect passphrase during the handshake.
* **Integration tests (loopback and Docker):**
  * Transfer a generated 2 GB file over `127.0.0.1`, checking peak memory usage (`Process.WorkingSet64`) and matching `SHA-256` hashes.
  * Test in an isolated Docker network with 10% packet loss emulated using `tc netem`.

---

## 7. Implementation Milestones

* [ ] **M1 (Scaffold and networking):** Set up the `.sln`, binary frame serializer, UDP beacon, and TCP connection on a local network.
* [ ] **M2 (Cryptography):** Implement X25519 + HKDF, HMAC passphrase verification, and the custom ARX/Shuffle layer.
* [ ] **M3 (Streaming transfer):** Implement 64 KB chunking, writing to a `.part` file, final `SHA-256` verification, and memory clearing (`ZeroMemory`).
* [ ] **M4 (CLI and documentation):** Integrate `Spectre.Console` and prepare a `README.md` with an architecture diagram and performance benchmarks.
