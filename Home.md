Welcome to the arweave-idm wiki!

Phase 1: Setup and registration. The first phase deals with the setup and registration of the parties.
1. Generate key pairs. Each entity generates a public-private key pair. An example of how key generation can be performed follows. For key management, one might use the ArConnect or ArDrive wallets.

`const crypto = require(’crypto’);

const { BbsBls12381G2KeyPair, BbsBls12381G2Signature } = require(’@digitalcredentials/bbs’);

const { JwtSigner, JwtVerifier } = require(’@digitalcredentials/did-jwt’);

async function generateKeyPair() { const keyPair = await BbsBls12381G2KeyPair.generate();
                                  return keyPair;
                                 }`