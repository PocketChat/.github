# PocketChat

PocketChat is an open-source, local-first messaging project. It is **in development and has not received an independent security review**. Do not rely on it for sensitive communications.

The [website](https://github.com/PocketChat/Pocket-Chat-Website) has a coming-soon branch; setup guides and product behavior are still being validated. For updates, follow the repositories below.

## The stack

| Repository | Role |
| --- | --- |
| [Drive-Frontend](https://github.com/PocketChat/Drive-Frontend) | Next.js interface for messages and account setup |
| [Drive-Backend](https://github.com/PocketChat/Drive-Backend) | Local FastAPI service for cryptography, keys, and passkey-encrypted conversation storage |
| [Relay-Server](https://github.com/PocketChat/Relay-Server) | FastAPI/PostgreSQL relay for public key bundles and pending encrypted messages |
| [Drive-Linker](https://github.com/PocketChat/Drive-Linker) | Scripts that connect and run the frontend and backend |
| [Pocket-Chat-Website](https://github.com/PocketChat/Pocket-Chat-Website) | Website and, on `launch-page`, a coming-soon page |
| [Issue-Tracking-Cross-Repo](https://github.com/PocketChat/Issue-Tracking-Cross-Repo) | Work that spans repositories |

## How messaging works

The local backend encrypts message content before the frontend sends it to a relay. The recipient retrieves encrypted messages and uses their local backend to decrypt them. Local conversation history is protected by a passkey.

The relay cannot read message content, but it does handle information needed to operate, including recipient IDs, public keys, and account creation timestamps. Operators may also observe connection metadata. **“Zero metadata” and “zero knowledge” are not accurate descriptions of the whole system.**

The current protocol uses X25519-based key agreement for message encryption and RSA identity signatures, not RSA encryption of message content. The ratchet and signature-verification paths have documented limitations; do not assume Signal-style forward secrecy or fully verified sender identity. Read the [backend protocol audit](https://github.com/PocketChat/Drive-Backend/blob/master/docs/PROTOCOL.md) and [relay security model](https://github.com/PocketChat/Relay-Server/blob/master/SECURITY_MODEL.md) for details, noting that the protocol audit is the more current description of the message-encryption path.

## Contributing and security

Issues and contributions are welcome in the relevant repository. For cross-repo work, see [Issue-Tracking-Cross-Repo](https://github.com/PocketChat/Issue-Tracking-Cross-Repo).

**Please do not report vulnerabilities in public issues.** Follow the [private reporting instructions](https://github.com/PocketChat/Drive-Backend/blob/master/SECURITY.md), or email [joe@moored.to](mailto:joe@moored.to).

The core software components are published under Apache-2.0; check each repository's license for details.
