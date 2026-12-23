# ZeroDrop

> **Work in progress** — ZeroDrop is currently under active development. Features and architecture may change.

ZeroDrop is a planned command-line tool for direct, encrypted peer-to-peer file transfer. The project is at an early stage; file transfer is not implemented yet.

## Architecture

```text
src/
  ZeroDrop.Core/       protocol, cryptography, sessions, transport interfaces
  ZeroDrop.Transport/  network connections between peers (implements Core interfaces)
  ZeroDrop.Cli/        command-line arguments and user interaction
tests/
  ZeroDrop.Tests/      unit and integration tests
```

`Core` depends on no other project, `Transport` depends on `Core`, and `Cli` wires them together. See the [technical design document](docs/architecture/technical_design_document_tdd_p2p_encrypted_file_transfer.md) for details and for where new code belongs.

## Development

Requires the .NET 10 SDK.

```sh
dotnet build
dotnet test
dotnet run --project src/ZeroDrop.Cli -- send <file_path>
```

This repository is an early development scaffold: `send` and `receive` are recognized but not implemented yet.
