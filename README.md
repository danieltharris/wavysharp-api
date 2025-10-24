# WavySharp API

A .NET web API and web app wrapper for Wavy WhatsApp CLI, packaged in a Docker container for easy deployment.

## Features

- Exposes Wavy CLI commands via REST API
- Simple web interface for sending/receiving WhatsApp messages
- Dockerized for seamless deployment

## Quick Start

```sh
docker build -t wavysharp .
docker run -p 8080:80 -e WAVY_CLI_CONFIG=... wavysharp
```

## API Reference

See [docs/API.md](docs/API.md) for endpoints.

## Contributing

PRs and issues welcome! See [CONTRIBUTING.md](CONTRIBUTING.md)

## License

MIT
