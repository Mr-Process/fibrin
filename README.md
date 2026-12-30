<div align="center">

<img src="docs/banner.svg" alt="fibrin — Hash it. Pin it to the vector." width="100%">

[![version](https://img.shields.io/badge/version-0.1.0-e11d48?style=flat-square)](CHANGELOG.md)
[![license](https://img.shields.io/badge/license-MIT-e11d48?style=flat-square)](LICENSE)
[![language](https://img.shields.io/badge/language-Blood-e11d48?style=flat-square)](https://github.com/anomalyco/blood)
[![tests](https://img.shields.io/badge/tests-passing-2ea043?style=flat-square)](#tests)
[![site](https://img.shields.io/badge/site-novaterraventures.digital-34d399?style=flat-square)](https://novaterraventures.digital/fibrin/)

**Hash it. Pin it to the vector.**


Site: https://novaterraventures.digital/fibrin/

[What it does](#what-it-does) · [Build and run](#build-and-run) · [Usage](#usage) · [Tests](#tests) · [License](#license)

</div>

A small Blood project — BLAKE3 hash test vectors in Blood..

![fibrin running in a terminal](docs/screenshot.png)

## What it does

- `blake3_hex(text)` hashes a string with `std.hash.blake3` and renders the 32-byte digest as lowercase hex.
- `blood_crypto` prints the BLAKE3 digest of the empty string and of `abc`.
- Two tests compare those digests with the official BLAKE3 test vectors.

## Build and run

Requires Blood 0.0.26 or newer.

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
blood test
blood build          # produces ./blood_crypto
```

## Usage

```sh
$ ./blood_crypto
empty  af1349b9f5f9a1a6a0404dea36dcc9499bcb25c9adc112b7cc9a93cae41f3262
abc    6437b3ac38465133ffb63b75273a8db548c558465d79db03fd359c6cd5bd9d85
```

## Tests

Run on 2026-12-29 with Blood 0.0.26 on macOS arm64:

```sh
$ blood check
ok: check
```

blood test: `ok listed=0 picked=2 executed=2 passed=2 failed=0 skipped=0 refused=0`

## How it works

- `hex32` converts a `[u8; 32]` digest with `std.enc.push_hex`.
- `blake3_hex` wraps `std.hash.blake3` over the string's bytes.
- The two test blocks assert the published BLAKE3 vectors for `""` and `"abc"`.
- Blood's crypto and TLS support is unaudited; this project checks against published vectors only and makes no security claim.

## Project layout

| Path | What it is |
| --- | --- |
| `main.blood` | Source |
| `package.blood` | Source |
| `docs/screenshot.png` | Captured run |
| `docs/banner.svg` | Banner |
| `docs/logo.svg` | Mark |
| `VERSION` | Version |
| `CHANGELOG.md` | History |
| `LICENSE` | MIT licence |

## Getting help and contributing

- **Issues and questions:** open an [issue](https://github.com/Mr-Process/fibrin/issues).
- **Contributing:** fork the repo, work on a branch, run `blood check` and `blood test`, and open a pull request.
- **Maintainer:** NovaTerra Ventures LLC ([Mr-Process](https://github.com/Mr-Process)).
- **Status:** v0.1.0, built on Blood 0.0.26. Blood is pre-alpha, so expect the language to move before 1.0.

## License

Copyright © 2026 NovaTerra Ventures LLC. Released under the [MIT License](LICENSE).

## About Blood

[Blood](https://github.com/anomalyco/blood) is a general-purpose language that compiles to native code and WebAssembly, with compile-time ownership checking, structured concurrency and built-in testing. Blood is early pre-alpha and changes before 1.0.

Install it, then check this project:

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
blood test
```
