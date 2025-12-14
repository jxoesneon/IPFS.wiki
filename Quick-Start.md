# Quick Start

## Offline Mode (No Networking)

```dart
import 'package:dart_ipfs/dart_ipfs.dart';

void main() async {
  // Create node in offline mode
  final node = await IPFSNode.create(
    IPFSConfig(dataDir: './ipfs_data', offline: true),
  );
  await node.start();

  // Add content
  final cid = await node.add('Hello, IPFS!');
  print('Added: $cid');

  // Retrieve content
  final content = await node.cat(cid);
  print('Retrieved: $content');

  await node.stop();
}
```

## Gateway Mode (HTTP Server)

```dart
final node = await IPFSNode.create(
  IPFSConfig(
    dataDir: './gateway_data',
    offline: true,
    gateway: GatewayConfig(enabled: true, port: 8080),
  ),
);
await node.start();
// Access at: http://localhost:8080/ipfs/<CID>
```

## P2P Mode (Full Network)

```dart
final node = await IPFSNode.create(
  IPFSConfig(
    dataDir: './p2p_data',
    offline: false,
    network: NetworkConfig(bootstrapPeers: [...]),
  ),
);
await node.start();
print('Peer ID: ${node.peerID}');
```

## Common Operations

| Operation | Code |
|-----------|------|
| Add file | `await node.addFile(file)` |
| Add bytes | `await node.addBytes(bytes)` |
| Add stream | `await node.addFileStream(stream)` |
| Get content | `await node.cat(cid)` |
| Pin content | `await node.pin(cid)` |
| Unpin | `await node.unpin(cid)` |

## Next Steps

- [[API-Reference]] - Full API docs
- [[Configuration]] - All options
