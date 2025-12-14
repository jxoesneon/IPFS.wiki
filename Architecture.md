# Architecture

## Layer Overview

```
┌─────────────────────────────────────┐
│         Application Layer            │
│   (Your Dart/Flutter Application)    │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│         dart_ipfs Public API         │
│  (IPFSNode, add, cat, pin, etc.)    │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│         Service Layer                │
│  Gateway │ RPC │ PubSub │ IPNS      │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│        Protocol Layer                │
│  Bitswap │ DHT │ MDNS │ Graphsync  │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│        Transport Layer               │
│    P2P Networking (p2plib-dart)     │
│    Crypto (secp256k1 + ChaCha20)    │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│         Storage Layer                │
│   UnixFS │ DAG-PB │ BlockStore       │
│   Datastore (Hive) │ Pinning         │
└─────────────────────────────────────┘
```

## Key Components

### Content Addressing
- **CID v0/v1** - Content identifiers
- **UnixFS** - File system abstraction
- **DAG-PB** - MerkleDAG structures

### Networking
- **Bitswap 1.2.0** - Block exchange
- **Kademlia DHT** - Distributed routing
- **PubSub** - Publish/subscribe messaging
- **MDNS** - Local peer discovery

### Security
- **secp256k1** - Key exchange (128-bit)
- **ChaCha20-Poly1305** - AEAD encryption
- **SHA-256** - Content hashing
