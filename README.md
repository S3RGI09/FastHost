# FastHost

[![CI](https://github.com/S3RGI09/FastHost/actions/workflows/ci.yml/badge.svg)](https://github.com/S3RGI09/FastHost/actions/workflows/ci.yml)

**A lightweight Python project for local HTML serving and SMTP experiments.**

FastHost contains two small, independent command-line scripts:

- **FastHost** (`fasthost.py`) — serves HTML content from a local HTTP socket.
- **FastMail** (`fastmail.py`) — demonstrates sending a plain-text email through an SMTP server.

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-GPL--3.0-blue.svg)](LICENSE)

## Components

### FastHost — local HTTP server

FastHost lets you provide HTML in either of two ways:

1. Enter HTML directly in the terminal.
2. Load an existing `.html` file from a directory.

It then listens on `localhost:8080` and returns the supplied HTML in response to incoming HTTP requests.

The implementation uses Python's standard-library `socket` module. It is intentionally minimal and is suitable for local previews, learning and simple experiments.

### FastMail — SMTP example

FastMail prompts for a recipient, subject and message body, then uses Python's `smtplib` to connect to an SMTP server using STARTTLS.

The current script contains placeholder SMTP host, username and password values. **It will not send mail until these settings are configured.** Do not replace the placeholders with real credentials and commit them to a public repository. Use a secure configuration approach before adapting this example for real accounts.

## Requirements

- Python 3
- No third-party Python packages are required by the current scripts.
- An SMTP account and provider settings are required only for FastMail.

## Installation

```bash
git clone https://github.com/S3RGI09/FastHost.git
cd FastHost
```

## Run FastHost

```bash
python3 fasthost.py
```

Choose whether to enter HTML manually or load it from a file. The server will be available at:

```text
http://localhost:8080
```

Stop the server with `Ctrl+C`.

An example page is available in [example.html](example.html).

## Run FastMail

```bash
python3 fastmail.py
```

Before using it, inspect `fastmail.py` and configure a legitimate SMTP provider. The repository version uses example placeholder values and is not ready to authenticate with a real mail account.

## Security and limitations

- FastHost binds to `localhost`, not to a public network interface.
- It is a minimal HTTP example, not a hardened web server. It does not implement production-grade request parsing, routing, concurrency, TLS or application security controls.
- Do not expose it directly to the public Internet or use it for production workloads.
- FastMail is a demonstration script. Do not store credentials in source code or commit secrets.
- Sending email is subject to your provider's authentication, rate limits and anti-abuse policies.

For production web hosting, use a maintained server such as [Nginx](https://nginx.org/) or [Apache HTTP Server](https://httpd.apache.org/). For production email delivery, use a properly configured mail provider and a secure secrets-management approach.

## Contributing

Issues and pull requests are welcome. Keep changes small, documented and suitable for the educational scope of the project.

## License

GNU General Public License v3.0. See [LICENSE](LICENSE).


## Project resources

- [Changelog](CHANGELOG.md)
- [Contributing guidelines](CONTRIBUTING.md)
- [Security policy](SECURITY.md)
