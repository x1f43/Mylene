# Mylene

Mylene is an interactive, command-line MP3 player built on a
client/server model for Linux, macOS, and Cygwin.

## Architecture & Components

To build and run Mylene, you need to select an audio backend and compile
the core components:

- **Audio Output Library:** Backends are available for Linux (OSS, ALSA,
  PipeWire), macOS (CoreAudio), and Cygwin (Windows audio).
- **`Mylene1f4`:** The main MPEG decoder and user interface server.
- **`Mylene0fa`:** The soundcard feeder.
- **`seek-h262`:** The underlying MPEG decoder library.

### Optional Components

- **`Mylene3e8`:** The client used to send commands to the server.
- **`aime`:** An application extension language interpreter that greatly
  extends `Mylene1f4`’s capabilities.

## Installation & Documentation

Check the repository’s build and install scripts to get started. Even if
they don’t work out of the box for your environment, they outline the
exact steps required to compile the project.

For detailed usage and configuration, refer to the included man pages
and documentation files.
