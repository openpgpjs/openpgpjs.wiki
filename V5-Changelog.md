## Functionality changes

- Generate V5 keys by default ([#1063](https://github.com/openpgpjs/openpgpjs/pull/1063))
- Generate ECC keys by default ([#1065](https://github.com/openpgpjs/openpgpjs/pull/1065))
- Use AEAD protection by default ([#1062](https://github.com/openpgpjs/openpgpjs/pull/1062))
- Remove SHA-1 from default preferred hash algorithms ([#1067](https://github.com/openpgpjs/openpgpjs/pull/1067))
- Remove 3DES and CAST5 from default preferred symmetric algorithms ([#1068](https://github.com/openpgpjs/openpgpjs/pull/1068))
- Remove Worker ([#1072](https://github.com/openpgpjs/openpgpjs/pull/1072))

## High-level API changes

- Rename config option names to camelCase ([#1088](https://github.com/openpgpjs/openpgpjs/pull/1088))
- Rename util function names to camelCase ([#1091](https://github.com/openpgpjs/openpgpjs/pull/1091))
- Rename enums to use camelCase ([#1093](https://github.com/openpgpjs/openpgpjs/pull/1093))
- `openpgp.key.read` and `openpgp.key.readArmored` now return only a single key object, or throw an error if the key failed to parse or if the key block contains multiple keys
- `openpgp.key.readAll` and `openpgp.key.readAllArmored` have been added. They return an array of key objects, or throw if any of the keys in the key block failed to parse
- `openpgp.encrypt`, `sign`, `encryptSessionKey`, `encryptKey` and `decryptKey` now return their result directly without wrapping it in a "results" object
- Remove the `detached` option of `openpgp.encrypt` (separately call `openpgp.sign({ message, privateKeys, detached: true })` instead; and don't forget to remove the `privateKeys` option from `openpgp.encrypt` as well if you do so, if you don't want the message to be signed inline)
- Add a new `openpgp.generateSessionKey` function
- Remove the `returnSessionKey` option of `openpgp.encrypt` (separately call `openpgp.generateSessionKey({ publicKeys })` instead and call `openpgp.encrypt({ sessionKey })` with the result)
- `openpgp.initWorker` now throws if Web Workers are not available or the worker failed to load

## Low-level API changes

- Rename `openpgp.packet.*` to `openpgp.*Packet`
- Rename `openpgp.packet.Userid` to `openpgp.UserIDPacket`
- Rename `openpgp.packet.Literal` to `openpgp.LiteralDataPacket`
- Rename `openpgp.packet.Compressed` to `openpgp.CompressedDataPacket`
- Rename `openpgp.packet.SymmetricallyEncrypted` to `openpgp.SymmetricallyEncryptedDataPacket`
- Rename `openpgp.packet.SymEncryptedIntegrityProtected` to `openpgp.SymEncryptedIntegrityProtectedDataPacket`
- Rename `openpgp.packet.SymEncryptedAEADProtected` to `openpgp.AEADEncryptedDataPacket`

[]()

- Rename `openpgp.enums.packet.userid` to `openpgp.enums.packet.userID`
- Rename `openpgp.enums.packet.literal` to `openpgp.enums.packet.literalData`
- Rename `openpgp.enums.packet.compressed` to `openpgp.enums.packet.compressedData`
- Rename `openpgp.enums.packet.symmetricallyEncrypted` to `openpgp.enums.packet.symmetricallyEncryptedData`
- Rename `openpgp.enums.packet.symEncryptedIntegrityProtected` to `openpgp.enums.packet.symEncryptedIntegrityProtectedData`
- Rename `openpgp.enums.packet.symEncryptedAEADProtected` to `openpgp.enums.packet.AEADEncryptedData`

[]()

- Rename `openpgp.message.generateSessionKey` to `openpgp.message.Message.generateSessionKey`
- Rename `openpgp.message.encryptSessionKey` to `openpgp.message.Message.encryptSessionKey`

## Examples

##### Parse one or more keys (armored)

Before:

```js
const publicKeys = (await openpgp.key.readArmored(armoredKeys)).keys;
```

After:

```js
const publicKeys = await openpgp.key.readAllArmored(armoredKeys);
```

##### Parse one key (armored)

Before:

```js
const privateKey = (await openpgp.key.readArmored(armoredKey)).keys[0];
```

After:

```js
const privateKey = await openpgp.key.readArmored(armoredKey);
```

##### Encrypt text message (armored)

Before:

```js
const message = openpgp.message.fromText(text);
const encrypted = await openpgp.encrypt({ publicKeys, message });
console.log(encrypted.data); // String
```

After:

```js
const message = openpgp.message.fromText(text);
const encrypted = await openpgp.encrypt({ publicKeys, message });
console.log(encrypted); // String
```

##### Encrypt text message (unarmored)

Before:

```js
const message = openpgp.message.fromBinary(data);
const encrypted = await openpgp.encrypt({ publicKeys, message, armor: false });
console.log(encrypted.message.packets.write()); // Uint8Array
```

After:

```js
const message = openpgp.message.fromBinary(data);
const encrypted = await openpgp.encrypt({ publicKeys, message, armor: false });
console.log(encrypted); // Uint8Array
```

##### Encrypt message (inspect packets)

Before:

```js
const encrypted = await openpgp.encrypt({ publicKeys, message, armor: false });
console.log(encrypted.message.packets); // Array
```

After:

```js
const encrypted = await openpgp.encrypt({ publicKeys, message, armor: false });
const message = await openpgp.message.read(encrypted.data);
message.packets.concat(await openpgp.stream.readToEnd(message.packets.stream, _ => _)); // Optional, if you want to inspect trailing signature packets
console.log(message.packets); // Array
```

##### Sign cleartext message (armored)

Before:

```js
const message = openpgp.cleartext.fromText(text);
const signed = await openpgp.sign({ privateKeys, message });
console.log(signed.data); // String
```

After:

```js
const message = openpgp.cleartext.fromText(text);
const signed = await openpgp.sign({ privateKeys, message });
console.log(signed); // String
```

##### Sign text message (unarmored)

Before:

```js
const message = openpgp.message.fromText(text);
const signed = await openpgp.sign({ privateKeys, message, armor: false });
console.log(signed.message.packets.write()); // Uint8Array
```

After:

```js
const message = openpgp.message.fromText(text);
const signed = await openpgp.sign({ privateKeys, message, armor: false });
console.log(signed); // Uint8Array
```

##### Detached-sign cleartext message (armored)

Before:

```js
const message = openpgp.cleartext.fromText(text);
const signed = await openpgp.sign({ privateKeys, message, detached: true });
console.log(signed.signature); // String
```

After:

```js
const message = openpgp.message.fromText(util.removeTrailingSpaces(text));
const signed = await openpgp.sign({ privateKeys, message, detached: true });
console.log(signed); // String
```

##### Detached-sign binary message (unarmored)

Before:

```js
const message = openpgp.message.fromText(text);
const signed = await openpgp.sign({ privateKeys, message, detached: true, armor: false });
console.log(signed.signature.packets.write()); // Uint8Array
```

After:

```js
const message = openpgp.message.fromText(text);
const signed = await openpgp.sign({ privateKeys, message, detached: true, armor: false });
console.log(signed); // Uint8Array
```

##### Verify signed text message (armored)

Before:

```js
const message = await openpgp.message.readArmored(armor);
const verified = await openpgp.verify({ publicKeys, message });
console.log(openpgp.util.nativeEOL(openpgp.util.decode_utf8(verified.data))); // String
console.log(verified.signatures); // Array
```

After:

```js
const message = await openpgp.message.readArmored(armor);
const verified = await openpgp.verify({ publicKeys, message });
console.log(verified.data); // String
console.log(verified.signatures); // Array
```

##### Verify signed binary message (unarmored)

Before:

```js
const message = await openpgp.message.read(binary);
const verified = await openpgp.verify({ publicKeys, message });
console.log(verified.data); // Uint8Array
console.log(verified.signatures); // Array
```

After:

```js
const message = await openpgp.message.read(binary);
const verified = await openpgp.verify({ publicKeys, message, format: 'binary' });
console.log(verified.data); // Uint8Array
console.log(verified.signatures); // Array
```

##### Encrypt session keys (armored)

Before:

```js
const encrypted = await openpgp.encryptSessionKey({ publicKeys, data, algorithm });
console.log(encrypted.message.armor()); // String
```

After:

```js
const encrypted = await openpgp.encryptSessionKey({ publicKeys, data, algorithm });
console.log(encrypted); // String
```

##### Encrypt session keys (unarmored)

Before:

```js
const encrypted = await openpgp.encryptSessionKey({ publicKeys, data, algorithm });
console.log(encrypted.message.packets.write()); // Uint8Array
```

After:

```js
const encrypted = await openpgp.encryptSessionKey({ publicKeys, data, algorithm, armor: false });
console.log(encrypted); // Uint8Array
```

##### Streaming-encrypt text message on Node.js (armored)

Before:

```js
const data = fs.createReadStream(filename, { encoding: 'utf8' });
const message = openpgp.message.fromText(data);
const encrypted = await openpgp.encrypt({ publicKeys, message });
encrypted.data.on('data', chunk => {
  console.log(openpgp.util.Uint8Array_to_str(chunk)); // String
});
```

After:

```js
const data = fs.createReadStream(filename, { encoding: 'utf8' });
const message = openpgp.message.fromText(data);
const encrypted = await openpgp.encrypt({ publicKeys, message });
encrypted.on('data', chunk => {
  console.log(chunk); // String
});
```

##### Streaming-encrypt binary message on Node.js (unarmored)

Before:

```js
const data = fs.createReadStream(filename);
const message = openpgp.message.fromBinary(data);
const encrypted = await openpgp.encrypt({ publicKeys, message, armor: false });
openpgp.stream.webToNode(encrypted.message.packets.write()).pipe(targetStream);
```

After:

```js
const data = fs.createReadStream(filename);
const message = openpgp.message.fromBinary(data);
const encrypted = await openpgp.encrypt({ publicKeys, message, armor: false });
encrypted.pipe(targetStream);
```

