# Secure Blockchain Voting PoC (Hackathon Ready)

This project is a working **proof of concept** for a secure voting system using:

- cryptographic voter identities (Ed25519 key pairs),
- email/phone OTP verification before voting,
- signed ballots (signature verification before acceptance),
- one-person-one-vote protection (nullifier-based double-vote prevention),
- hash-chained immutable vote ledger (blockchain-style blocks + proof-of-work),
- live tally and chain integrity check.

## Why this is strong for a hackathon

- Demonstrates **security primitives**, not just CRUD.
- Shows **tamper resistance** through an auditable chain.
- Produces a clear end-to-end demo in under 5 minutes.
- Easy to explain and extend to smart contracts / ZK in future version.

## Architecture

### Components

1. `src/server.js` - API server + static frontend hosting.
2. `src/electionService.js` - core election logic.
3. `src/cryptoUtils.js` - key generation, signatures, verification, nullifier.
4. `src/blockchain.js` - block creation, mining, hash chaining, chain validation.
5. `public/` - browser UI for demo.

### Security flow

1. Register voter with name + email/phone -> generate key pair.
2. Request OTP via email or phone channel and verify OTP.
3. Build ballot payload (voterId, electionId, candidate, timestamp).
4. Sign ballot with private key.
5. Server verifies signature with stored public key.
6. Server computes voter+election nullifier:
   - if already used => reject as double vote.
7. Accepted vote is added as transaction in a new mined block.
8. Tally reads votes from chain only.

## Run locally

```bash
npm install
npm start
```

Then open [http://localhost:3000](http://localhost:3000).

## Step-based UI pages

- `index.html` -> navigation home
- `register.html` -> voter registration + OTP request/verification
- `vote.html` -> status check + cast vote (blocked if not verified)
- `dashboard.html` -> live tally + chain snapshot

## Demo script for judges (2-4 min)

1. Register voter "Rahul" with email/phone.
2. Request OTP and verify.
3. Open cast-vote page and show status = registered + verified.
4. Vote for candidate.
5. Show live dashboard tally increasing.
6. Try second vote with same voter -> rejected.
7. Open blockchain view -> show block hashes and `isValid: true`.

## API endpoints

- `GET /api/health`
- `GET /api/election`
- `POST /api/register` -> `{ name, email?, phone? }`
- `GET /api/voter/:voterId/status`
- `POST /api/otp/request` -> `{ voterId, channel: "email" | "phone" }`
- `POST /api/otp/verify` -> `{ voterId, otp }`
- `POST /api/ballot/sign` -> `{ voterId, privateKeyPem, electionId, candidate }`
- `POST /api/vote` -> `{ payload, signature }`
- `GET /api/tally`
- `GET /api/chain`

## Threat model and mitigations (PoC scope)

- **Tampering with stored votes** -> hash-linked blocks + validation.
- **Fake ballots** -> digital signature verification.
- **Duplicate voting** -> deterministic nullifier lock.
- **Unauthorized candidate injection** -> strict candidate allowlist.

## Limitations (be transparent in presentation)

- Keys are generated server-side for demo speed (production: self-custodied wallets or HSM/secure enclave).
- No biometric/KYC identity layer.
- No true decentralized network consensus yet (single-node chain).
- Privacy is partial (no full anonymity set / zero knowledge yet).

## Future roadmap

1. Move vote logic to Solidity smart contract on Ethereum L2.
2. Add wallet-based authentication (MetaMask).
3. Add zk-proof based anonymous eligibility checks.
4. Add multi-node consensus and external auditor dashboards.

## Presentation slide one-liner

"We built a secure, auditable digital voting PoC where each ballot is cryptographically signed, immutably recorded on a hash-linked ledger, and protected from duplicate voting."
