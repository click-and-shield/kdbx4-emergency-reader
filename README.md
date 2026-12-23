# KeepassXC database emergency reader

I wanted a portable standalone executable that I can use to read a KeePassXC database.

By _portable standalone executable_, I mean a zero-dependency executable that does not require any installer.

Such an executable does not exist. Thus, I decided to write one... with a little help of AI.

> **WARNING**: this application is intended to be used in emergency situations.
> Typically:
> - You only have your database file and this application on a USB key.
> - You cannot use your own computer, nor your smartphone, to read the database.
>
> You have no choice but to use a _potentially_ insecure device.
> The risk is that someone steals your database file and your password.

## Installation

Just download the executable for your OS and architecture.

You should configure the `PATH` environment variable to make the executable available from anywhere.

## Usage

- [version 1.0.0](doc/usage-v1.0.0.md)

## Compilation

- [Compilation under Linux and macOS](doc/compile-linux-mac.md)
- [Compilation under Windows](doc/compil-windows.md)

## Execute unit tests

  ```
  go test -v -cover ./...
  ```
