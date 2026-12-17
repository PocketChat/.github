# PocketChat Ecosystem

Welcome to PocketChat - a three-part stack for secure, end-to-end encrypted messaging that prioritises privacy, user control and coolness.

**WARNING** - This software has not received external security review and may contain vulnerabilities and may not necessarily meet its stated security goals. Do not use it for sensitive use cases, and do not rely on its security until it has been reviewed. Work in progress.
## Overview

PocketChat consists of three main components that work together to provide secure messaging:

1. **[Drive Backend](https://github.com/pocketchat/drive-backend)** - Local API server handling encryption and storage
2. **[Drive Frontend](https://github.com/pocketchat/drive-frontend)** - React/Next.js user interface
3. **[Relay Server](https://github.com/pocketchat/relay-server)** - Encrypted-message relay service

If you haven't yet figured it out, one for each dot in our logo.

## Quick Start

### For Users

1. **Visit the PocketChat website**: [pocketchat.joebroughton.tech](https://pocketchat.joebroughton.tech)
2. **Coming soon**: The website's `launch-page` branch is a placeholder while setup instructions are being validated
3. **For developers**: The Drive Linker coordinates the components, but the stack is not ready for sensitive use

We host an optional default Relay Server instance for you, but feel free to set up your own!

Current relay status and version:&nbsp;
![PocketChat-Hosted Relay Status](https://img.shields.io/badge/dynamic/json?url=https://pocketchatrelay.joebroughton.tech/version&query=$.version&color=brightgreen&label=Version)


### For Developers

Each repository contains developer-focused documentation. Check out the READMEs in the appropriate repositories.

## Architecture

### Security Model

Check out the [backend protocol audit](https://github.com/PocketChat/Drive-Backend/blob/master/docs/PROTOCOL.md) and [relay security model](https://github.com/PocketChat/Relay-Server/blob/master/SECURITY_MODEL.md) for the real detail. The relay model's RSA message-encryption description is outdated.

PocketChat aims to keep message content private from the relay, though the relay still handles metadata needed to operate:

- **End-to-End Encryption**: Messages encrypted client-side before transmission
- **Multi-Layer Security**: X25519 + AES for message content, RSA for identity signatures, and passkey-based local storage encryption
- **Digital Signatures**: Messages are signed; signature verification is still being hardened
- **Local-First**: Conversations are stored locally under passkey encryption

### Component Interaction


```
                       ┌─────────────────┐
                       │   Drive Linker  │
                       │   (Setup Tool)  │
                       └─────────────────┘
                          │           │
                          ▼           ▼
        ┌─────────────────┐           ┌─────────────────┐
        │  Drive Frontend │──────────▶│  Drive Backend  │
        │   (Next.js UI)  │◀──────────│  (FastAPI Local)│
        └─────────────────┘           └─────────────────┘
                ▲ │
                │ ▼
        ┌─────────────────┐
        │  Relay Server   │
        │ (Message Relay) │
        └─────────────────┘
```

### (Simplified) Data Flow

1. **Message Creation**: User types message in Frontend
2. **Local Encryption**: Backend encrypts with recipient's public key
3. **Relay Transmission**: Encrypted message sent to Relay Server
4. **Message Retrieval**: When online, recipient's frontend polls Relay Server
5. **Local Decryption**: Backend decrypts with recipient's private key; messages can then be saved locally
6. **Display**: Frontend displays decrypted message

## Repository Structure

### [Drive Backend](https://github.com/pocketchat/drive-backend)

- **Language**: Python (FastAPI)
- **Purpose**: Local encryption, key management, and storage
- **Key Features**: Message encryption, digital signatures, encrypted local storage

### [Drive Frontend](https://github.com/pocketchat/drive-frontend)

- **Language**: TypeScript (Next.js/React)
- **Purpose**: User interface and client-side operations
- **Key Features**: Chat interface, enrollment wizard, responsive design

### [Relay Server](https://github.com/pocketchat/relay-server)

- **Language**: Python (FastAPI + PostgreSQL)
- **Purpose**: Encrypted-message relay
- **Key Features**: Identity authentication, public key bundles, pending message storage

### [Drive-Linker](https://github.com/pocketchat/drive-linker)

- **Language**: System scripts + submodules
- **Purpose**: Quick single repo pull and command for running Drive-Frontend and Drive-Backend
- **Key Features**: One liner start command

### [Website](https://github.com/pocketchat/pocket-chat-website)

- **Language**: TypeScript (Next.js)
- **Purpose**: Coming-soon page (`launch-page` branch) and draft documentation (`master`)
- **Key Features**: Draft interactive guides, multi-platform instructions

## Version Compatibility

Versions are still evolving; check the individual repositories for compatibility before trying the stack.

## Contributing

We welcome contributions! Start with the READMEs and issues in the relevant repositories:

- [Drive Backend](https://github.com/PocketChat/Drive-Backend)
- [Drive Frontend](https://github.com/PocketChat/Drive-Frontend)
- [Relay Server](https://github.com/PocketChat/Relay-Server)

### Coordinated Development

When contributing across repositories:

1. **Version Sync**: Major.minor versions must match across repos
2. **Testing**: Test integration between all three components
3. **Documentation**: Update relevant documentation in all affected repos
4. **Security**: Follow our security guidelines for cryptographic changes

## Security

Security is our top priority. Please review:

- [Security Model Documentation](https://github.com/pocketchat/relay-server/blob/master/SECURITY_MODEL.md)
- [Vulnerability Reporting](https://github.com/pocketchat/drive-backend/blob/master/SECURITY.md)

### Reporting Security Issues

**Do not report security vulnerabilities through public issues.**

Email: [joe@moored.to](mailto:joe@moored.to)

## License

All PocketChat components are licensed under the Apache License 2.0, which requires attribution and preserves copyright notices.

- [Drive Backend License](https://github.com/pocketchat/drive-backend/blob/master/LICENSE)
- [Drive Frontend License](https://github.com/pocketchat/drive-frontend/blob/master/LICENSE)
- [Relay Server License](https://github.com/pocketchat/relay-server/blob/master/LICENSE)
- [Website License](https://github.com/pocketchat/pocket-chat-website/blob/master/LICENSE)

## Community

- **Issues**: Report bugs and request features in individual repositories
- **Discussions**: General questions and community chat
- **Documentation**: Draft guides are in the [website repository](https://github.com/PocketChat/Pocket-Chat-Website); the coming-soon page is on `launch-page`

## Roadmap

- Lets see where things go

---

**PocketChat** - Privacy is right in your pocket.
