# Adelos Protocol

Privacy-preserving stealth transfers on Solana using Single-Key Stealth Addresses (SKSA).

## 🔐 What is Adelos?

Adelos enables **private transactions** on Solana by generating unique stealth addresses for each transfer. Only the intended recipient can detect and claim the funds, making transactions **unlinkable** to their main wallet.

### Key Features

- **Stealth Addresses**: Each transfer goes to a unique, one-time address
- **Unlinkability**: No on-chain connection between sender and receiver's main wallet
- **Non-interactive**: Sender only needs receiver's registered public key
- **Full Withdrawal**: Receiver can withdraw funds to any wallet

## 📦 Project Structure

```
adelos/
├── anchor/           # Solana smart contract (Anchor)
├── sdk/              # TypeScript SDK (@adelos/sdk)
├── demo-dapp/        # Next.js demo application
└── README.md
```

## 🚀 Quick Start

### 1. Install SDK

```bash
npm install @adelos/sdk
```

### 2. Initialize SDK

```typescript
import { AdelosSDK, AdelosIndexer, derivePublicKey } from "@adelos/sdk";

const sdk = new AdelosSDK({
  rpcUrl: "https://api.devnet.solana.com",
  debug: true
});
```

### 3. Register Identity (Receiver)

```typescript
// Unlock privacy (deterministic key from wallet signature)
const metaSk = await sdk.unlockPrivacy(signMessage);
const metaPk = derivePublicKey(metaSk);

// Register on-chain
// const tx = await sdk.createRegisterTransaction(publicKey, metaPk);
const signedTx = await signTransaction(tx);
await sdk.sendAndConfirm(signedTx);
```

### 4. Send Stealth Transfer (Sender)

```typescript
// Check if recipient is registered
const registry = await sdk.getRegistry(recipientPubkey);

if (registry.exists) {
  // Create and send stealth transfer
  const { transaction, stealthAddress, memo } = await sdk.createStealthTransfer(
    senderPubkey,
    recipientPubkey,
    0.1, // SOL amount
    "v0"
  );
  
  const signedTx = await signTransaction(transaction);
  await sdk.sendAndConfirm(signedTx);
}
```

### 5. Scan & Withdraw (Receiver)

```typescript
import { AdelosIndexer } from "@adelos/sdk";

// Initialize indexer
const indexer = new AdelosIndexer(connection);

// Scan for incoming stealth transfers
const transfers = await indexer.scanForStealthTransfers(metaSk, metaPk, 50);

// Withdraw to any address
for (const tx of transfers) {
  const withdrawable = indexer.prepareWithdraw(tx, metaSk, metaPk);
  
  const { signature } = await sdk.createWithdrawTransaction(
    withdrawable.stealthSecretKey,
    tx.stealthAddress,
    destinationPubkey
  );
}
```

## 📖 Documentation

- [SDK Documentation](./sdk/README.md)
- [Smart Contract](./anchor/README.md)
- [Demo dApp](./demo-dapp/README.md)

## 🔗 Links

- **Program ID (Devnet)**: `7T1UxHJ6psKiQheKZXxANu6mhgsmgaX55eNKZZL5u4Rp`
- **NPM Package**: [@adelos/sdk](https://www.npmjs.com/package/@adelos/sdk)
- **GitHub**: [github.com/pfrfrfr/adelos](https://github.com/pfrfrfr/adelos)

## 🔒 Cryptography

Adelos uses industry-standard cryptographic primitives:

| Component | Algorithm |
|-----------|-----------|
| Elliptic Curve | Ed25519 |
| Key Exchange | ECDH (X25519) |
| Hash Function | SHA-256 |
| Signature | EdDSA |

### How It Works

1. **Receiver registers** a meta public key derived from their wallet signature
2. **Sender generates** an ephemeral keypair and computes ECDH shared secret
3. **Stealth address** is derived: `P_stealth = P_meta + G · H(shared_secret)`
4. **Receiver scans** memo program for ephemeral keys and trial-decrypts
5. **Receiver recovers** stealth private key: `s_stealth = s_meta + H(S) mod n`

## 🛡️ Security

For security issues, please email: albary6700@gmail.com

## 📄 License

MIT
