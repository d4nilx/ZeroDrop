# ZeroDrop

> **Work in progress** — ZeroDrop is currently under active development. Features and architecture may change.

ZeroDrop is a planned command-line tool for direct, encrypted peer-to-peer file transfer. The project is at an early stage; file transfer is not implemented yet.

## Planned architecture

- **CLI** — command-line arguments and user interaction.
- **Core** — transfer sessions, peer discovery, protocol, and cryptography.
- **Transport** — network connections between peers.
- **Tests** — unit and integration tests for the protocol and transfer flow.

The current solution is a .NET 10 console application. See the [technical design document](docs/architecture/technical_design_document_tdd_p2p_encrypted_file_transfer.md) for the draft design.

## Development status

This repository is an early development scaffold. Build and usage instructions will be added as the first features are implemented.
