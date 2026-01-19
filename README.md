# XAI Faucet

Token faucet web application for the XAI testnet.

## Overview

This faucet allows developers to request testnet XAI tokens for development and testing purposes.

## Requirements

- Python 3.9+
- Redis (for rate limiting)

## Quick Start

1. Copy the environment template:
   ```bash
   cp .env.example .env
   ```

2. Edit `.env` with your configuration

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Run the faucet:
   ```bash
   python faucet.py
   ```

## Docker

```bash
docker build -t xai-faucet .
docker run -p 8080:8080 --env-file .env xai-faucet
```

## Configuration

See `.env.example` for available configuration options.

## Public Endpoint

The testnet faucet is available at: https://testnet-faucet.xaiblockchain.com

## License

See [LICENSE](LICENSE) for details.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidelines.
