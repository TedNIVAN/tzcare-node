# tzcare-node

IoT node that collects user alerts from a serial-connected MCU, decrypts them with AES-CBC, and records them on the Tezos blockchain via a smart contract invocation.

## Overview

`app.js` opens a serial port, reads encrypted alert payloads line-by-line, decrypts each payload with AES-CBC using configured key material, then invokes a Tezos contract through [ConseilJS](https://github.com/Cryptonomic/ConseilJS) so the decrypted alert is stored on-chain.

## Prerequisites

- [Node.js](https://nodejs.org/) LTS (20.x recommended for tooling/CI)
- npm (bundled with Node.js)
- Build tools and `libudev` development headers if you need native modules (`serialport`, Ledger/`node-hid`) for a live device run
- A serial-attached MCU that emits AES-encrypted alert data
- A funded Tezos account and deployed contract for alert recording

## Installation

```bash
git clone https://github.com/TedNIVAN/tzcare-node.git
cd tzcare-node
npm install
```

For CI or syntax-only checks on modern Node (where older native addons may not compile), use:

```bash
npm ci --ignore-scripts
```

## Configuration

Copy the sample environment file and fill in your values:

```bash
cp .env_sample .env
```

| Variable | Description |
| --- | --- |
| `SERIAL_DEVICE` | Path to the serial device (for example `/dev/ttyUSB0`) |
| `SERIAL_SPEED` | Baud rate as a JSON number (for example `9600`) |
| `NODE` | Tezos node RPC URL |
| `PUBLIC_KEY` | Tezos account public key |
| `PRIVATE_KEY` | Tezos account private key |
| `PUBLIC_KEY_HASH` | Tezos account public key hash (tz1… / tz2… / tz3…) |
| `CONTRACT_ADDRESS` | Address of the alert-recording smart contract |
| `AES_KEY` | AES key as a JSON array of bytes |
| `IV` | AES CBC initialization vector as a JSON array of bytes |

## Usage

With `.env` configured and the MCU connected:

```bash
node app.js
```

The process listens on the serial port. When encrypted alert data arrives, it decrypts the payload and submits a contract invocation to Tezos.

## Tests

Run a lightweight syntax smoke check (safe in CI; does not open serial ports):

```bash
npm test
```

This runs `node --check app.js`.

## License

ISC © Ted NIVAN
