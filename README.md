> [!IMPORTANT]
> **This repository has been archived and merged into [Granddave/aegis-rs](https://github.com/Granddave/aegis-rs)** (under `crates/aegis-vault-utils`).
>
> The `aegis-vault-utils` crate continues to be maintained and published to [crates.io](https://crates.io/crates/aegis-vault-utils) from that repository. Please open any issues or pull requests in [Granddave/aegis-rs](https://github.com/Granddave/aegis-rs).

[![ci](https://github.com/Granddave/aegis-vault-utils/actions/workflows/ci.yml/badge.svg)](https://github.com/Granddave/aegis-vault-utils/actions)
[![dependency status](https://deps.rs/repo/github/granddave/aegis-vault-utils/status.svg)](https://deps.rs/repo/github/granddave/aegis-vault-utils)
[![Crates.io Version](https://img.shields.io/crates/v/aegis-vault-utils)](https://crates.io/crates/aegis-vault-utils)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)

# Aegis 2FA Authenticator Vault Utilities

Utility crate for interacting and generating OTP codes from a backup vault from the Android app [Aegis Authenticator](https://github.com/beemdevelopment/Aegis).


## Features

- Decryption of the 256 bit AES-GCM encrypted vault 🔓
- OTP generation 🕒

## Usage

See [the documentation](https://docs.rs/aegis-vault-utils).


## Used in

- [aegis-rs](https://github.com/Granddave/aegis-rs) (CLI tool)


# Related projects

- [aegis-vault](https://crates.io/crates/aegis-vault)


# License

This project is licensed under the GNU General Public License v3.0. See the [LICENSE](LICENSE) file for details.
