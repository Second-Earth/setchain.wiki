## Installation Instructions

Follow the appropriate link below to find installation instructions for
your platform.

- [Installation Instructions for Mac OS X](#installation-instructions-for-mac-os-x)
- [Installation Instructions for Windows](#installation-instructions-for-windows)
- [Installation Instructions for Linux/Unix](#installation-instructions-for-linux/unix)
  - [Ubuntu](#ubuntu)

### Installation Instructions for Mac OS X

#### Building set (command line client)

Clone the repository to a directory of your choosing:

```shell
git clone https://github.com/Second-Earth/setchain
```

Building `set` requires the Go compiler:

```shell
brew install go
```

Finally, build the `set` program using the following command.

```shell
cd setchain
make all
```

You can now run `build/bin/set` to start your node.

### Installation Instructions for Windows

TBD

### Installation Instructions for Linux/Unix

#### Ubuntu

##### Building set (command line client)

Clone the repository to a directory of your choosing:

```shell
git clone https://github.com/Second-Earth/setchain
```

Install latest distribution of [Go](https://golang.org/) if you don't have it already.

Finally, build the `set` program using the following command.

```shell
cd setchain
make all
```

You can now run `build/bin/set` to start your node.
