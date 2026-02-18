Welcome to the arweave-idm wiki!

We exemplify a possible implementation of IdM on Arweave, indicating all the necessary steps. We consider three phases: **_Phase 1 - Setup and_**
**_registration_**, _**Phase 2 - VCs and zk-proofs generation**_, and _**Phase 3 - Identity verification**_. Phase 1 deals with registering the parties, including the generation of the keys and the creation of the DID documents. Phase 2 focuses on generating the VCs and the zk-proofs used to attest identity claims. Phase 3 consists of verifying the identity claims. For each phase, we provide sample code written in Javascript for exemplification.

***

1. _**Phase 1: Setup and registration**_. The first phase deals with the setup and registration of the parties.


***
> * Generate key pairs. Each entity generates a public-private key pair. An example of how key generation can be performed follows. For key management, one might use the ArConnect or ArDrive wallets.

`const crypto = require(’crypto’);`

`const { BbsBls12381G2KeyPair, BbsBls12381G2Signature } = require(’@digitalcredentials/bbs’);`

`const { JwtSigner, JwtVerifier } = require(’@digitalcredentials/did-jwt’);`

`async function generateKeyPair() {`

`const keyPair = await BbsBls12381G2KeyPair.generate();`

`return keyPair;`

`}`


***
