# Exiled Core — Official Releases

This public repository is reserved for **official Exiled Core application distribution and authenticated update files**. Application source code and private signing keys are not stored here.

## Release status

**0.4.7 stable (CP-04) is approved for public distribution.** [Download the official installer](https://github.com/WalkerARPG/Exiled-Core-Releases/releases/tag/v0.4.7).

The owner verified Windows installation, data preservation and Defender acceptance and authorized distribution with inherited dependency and packaging findings outstanding. The signed production manifest is published; live version-to-version updater acceptance remains pending. Installer SHA-256: `4d9036a64be298941085e7bbc2b1ce5a0e0aae492e9d896270e7e614b1820132`.

## Verification

Accepted releases will include:
- A Windows installer and its exact byte-size and SHA-256 checksum.
- An Ed25519-signed update manifest. The signature authenticates the manifest; the SHA-256 value authenticates the downloaded installer against the signed manifest.
- A release record describing the version, security acceptance and build provenance.

A GitHub-hosted file or Actions artifact is **not automatically security accepted**. Installer execution, Microsoft Defender testing and updater behavior must pass separate release gates.

## Repository boundaries

- **Public release repository:** vetted installers, signed manifests and public checksum records.
- **Private development repository:** source, workflows, tests and development artifacts.
- **Offline signer:** owner-controlled private key; never commit or upload it.
- **Legacy Cloudflare updater:** retained until a tested migration is accepted. Existing installations do not change their update URL merely because this repository exists.

Development and production feeds must use their corresponding channel and trust anchors. Only authenticated manifests and owner-approved release assets are authorized.

## Reporting issues

Do not post personal game logs, player profiles, private keys or sensitive system information in public issues.
