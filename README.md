# ALPHA LAB Update Feed

This public repository is reserved exclusively for signed ALPHA LAB Windows update releases.

## Contents

- Published Windows x64 installer and portable packages.
- `latest.json`, generated and signed by the ALPHA LAB release pipeline.
- Versioned release assets.

## Security boundaries

- The application source code remains in the private `ALPHALMS/ALAS` repository.
- Never upload source code, private signing keys, certificates, PFX files, or CI secrets here.
- Update manifests must be signed with the offline-provisioned Ed25519 release key.
- Clients must verify the manifest signature, package size, SHA-512 digest, and Windows Authenticode publisher identity before installation.
- A public release is not automatically trusted merely because it is hosted here.

## Release status

No production releases have been published. This repository is an empty update-feed destination until release signing, publisher pinning, and end-to-end Windows verification are complete.
