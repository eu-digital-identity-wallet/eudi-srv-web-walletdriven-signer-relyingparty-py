# EUDI Wallet-driven Relying Party

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)

:heavy_exclamation_mark: **Important!** Before you proceed, please read
the [EUDI Wallet Reference Implementation project description](https://github.com/eu-digital-identity-wallet/.github/blob/main/profile/reference-implementation.md)

## Table of Contents

- [EUDI Wallet-driven Relying Party](#eudi-wallet-driven-relying-party)
  - [Table of contents](#table-of-contents)
  - [Overview](#overview)
  - [Disclaimer](#disclaimer)
  - [Deployment](#deployment)
  - [How to Contribute](#how-to-contribute)
  - [License](#license)
    - [Third-party component licenses](#third-party-component-licenses)
    - [License details](#license-details)

## Overview

This repository contains the implementation of Relying Party (RP) Web Service for the Wallet-driven release of the remote Qualified Electronic Signature (rQES) component.

This service allows documents to be signed using the EUDI Wallet. The user can select a sample document, which is then sent for signing in the EUDI Wallet. The service then waits for a response from the Wallet.

> **Note:** This service was developed for testing purposes and is not intended for production use.

The service also supports the EUDIW-centric signing flow profile defined in Annex A of [ETSI TS 119 432 v1.3.1](https://www.etsi.org/deliver/etsi_ts/119400_119499/119432/01.03.01_60/ts_119432v010301p.pdf), "OpenID4VP EUDIW-centric signing flow profile". Signed documents are returned out-of-band, through an HTTP POST from the Wallet to the `responseURI`, as shown below:

```mermaid
sequenceDiagram
    title EUDIW-centric signing flow (Annex A, out-of-band response)
    participant RP as Relying Party
    participant W as Wallet

    RP->>W: Deep link or QR code (client_id, request_uri)
    W->>RP: GET request_uri
    RP-->>W: Signed JAR {dcql_query, transaction_data, nonce, state, ...}
    Note over W: Verify JAR, decode qesRequest
    loop each signatureRequest
        W->>RP: GET href
        RP-->>W: Document
        Note over W: Verify checksum
    end
    Note over W: Wallet-centric signature flow abstraction
    W->>RP: POST responseURI {documentWithSignature: [...]} or {signatureObject: [...]}
    RP-->>W: 200 OK
    W->>RP: POST response_uri (empty presentation, state)
    RP-->>W: 200 OK {redirect_uri}
    Note over W: Redirect user to redirect_uri
```

## Disclaimer

The released software is an initial development release version:

- The initial development release is an early endeavor reflecting the efforts of a short timeboxed
  period, and by no means can be considered as the final product.
- The initial development release may be changed substantially over time, might introduce new
  features but also may change or remove existing ones, potentially breaking compatibility with your
  existing code.
- The initial development release is limited in functional scope.
- The initial development release may contain errors or design flaws and other problems that could
  cause system or other failures and data loss.
- The initial development release has reduced security, privacy, availability, and reliability
  standards relative to future releases. This could make the software slower, less reliable, or more
  vulnerable to attacks than mature software.
- The initial development release is not yet comprehensively documented.
- Users of the software must perform sufficient engineering and additional testing in order to
  properly evaluate their application and determine whether any of the open-sourced components is
  suitable for use in that application.
- We strongly recommend not putting this version of the software into production use.
- Only the latest version of the software will be supported

## Deployment

### Pre-requisites:

- Python v3.10 or higher
- Flask v2.3 or higher

Click [here](install.md) for detailed installation instructions.

## How to contribute

We welcome contributions to this project. To ensure that the process is smooth for everyone
involved, follow the guidelines found in [CONTRIBUTING.md](CONTRIBUTING.md).

## License

### Third-party component licenses

See [licenses.md](licenses.md) for details.

### License details

Copyright (c) 2024 European Commission

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
