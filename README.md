# Exiled Core — Official Releases

This public repository is reserved for **official Exiled Core application distribution and authenticated update files**. Application source code and private signing keys are not stored here.

## Release status

**No release is approved or published through this repository yet.** Until an installer is explicitly marked as accepted, do not treat previously uploaded or historical build artifacts as approved downloads.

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

Development and production feeds must use their corresponding channel and trust anchors. No public update is authorized by this README.

## Reporting issues

Do not post personal game logs, player profiles, private keys or sensitive system information in public issues.
