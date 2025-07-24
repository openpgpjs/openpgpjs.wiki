OpenPGP.js v6 adds support for the new version of the OpenPGP specification, [RFC 9580](https://datatracker.ietf.org/doc/rfc9580/). It also increases compliance with the specification, as demonstrated by the [OpenPGP interoperability test suite](https://sequoia-pgp.gitlab.io/openpgp-interoperability-test-suite/results.html?impls=192).

OpenPGP.js v6 only makes minor API changes compared to v5.

Here we list a summary of the main changes:

### Platform support changes
- The library is now declared as a `module` (`type: module` in package.json), and declares exports, alongside the legacy package.json entrypoints, which should ensure backwards compatibility. Still, bundlers might be affected by the package.json changes depending on how they load the library.
- Node.js:
  - Drop support for Node.js versions below 18 (OpenPGP.js v5 supported Node.js v14 and above).
  - Streaming: drop support for native Node Readable stream: require passing Node Web Streams (#1716)
- Web:
  - Require availability of the Web Crypto API's `SubtleCrypto` (insecure contexts are no longer supported, as `SubtleCrypto` is not available there)
  - Require availability of the Web Streams API, since it's now supported in all browsers (applications can load a polyfill if they need to support older browser versions: see [README](https://github.com/openpgpjs/openpgpjs/tree/v6.0.0#platform-support))
  - Require availability of native `BigInt`s (not supported by e.g. Safari 13 and below, see [full compatibility table](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/BigInt#browser_compatibility))
  - Argon2 has been added as S2K algorithm (on all platforms). For performance reasons, the implementation relies on a WASM module, thus web apps might need to make changes to their CSP policy in order to use the feature. Alternatively, since the Argon2 WASM module is only loaded if needed, apps can manually reject password-encrypted messages and private keys which use Argon2 by checking e.g. `SymEncryptedSessionKeyPacket.s2k?.type === 'argon2'` or `SecretKeyPacket|SecretSubkeyPacket.keyPacket.s2k?.type  === 'argon2'`.

### Breaking API changes
* Ensure primary key meets strength and algo requirements when encrypting/verifying/signing using subkeys (https://github.com/openpgpjs/openpgpjs/pull/1719)
* `read[Private]Key`: support parsing key blocks (return first parsable key); previously, parsing would fail if a block with more than one key was given in input (https://github.com/openpgpjs/openpgpjs/pull/1755)
* `PrivateKey.getDecryptionKeys` will now throw if no decryption key is found (https://github.com/openpgpjs/openpgpjs/pull/1789). Previously, an empty array was returned. As a consequence of this change, some `openpgp.decrypt` errors will be more specific.
* Refuse to use keys without key flags (see `config.allowMissingKeyFlags` below)
* Randomize v4 and v5 signatures via custom notation (https://github.com/openpgpjs/openpgpjs/pull/1737): while this notation solution is interoperable, it will reveal that the signature has been generated using OpenPGP.js, which may not be desirable in some cases. For this reason, the option `config.nonDeterministicSignaturesViaNotation` (defaulting to true) has been added to turn off the feature. 
* AEAD-encrypted v4 keys from OpenPGP.js v5 or older (namely keys generated _without_ `.v5Keys` flag and encrypted with `config.aeadProtect = true`) cannot be decrypted by OpenPGP.js v6 (via `decryptKey`) out-of-the-box (see `config.parseAEADEncryptedV4KeysAsLegacy` below) (#1672)
* Parsing of v5 keys and v5 signatures now requires turning on the corresponding config flag (see `config.enableParsingV5Entities` below). The affected entities are non-standard, and in the RFC 9580 they have been superseded by v6 keys, v6 signatures and SEIPDv2 encrypted data, respectively. However, generation of v5 entities was supported behind config flags in OpenPGP.js v5, and some other libraries, hence parsing them might be necessary in some cases. (https://github.com/openpgpjs/openpgpjs/pull/1774 , https://github.com/openpgpjs/openpgpjs/pull/1779)

#### Configuration changes
- RFC 9580 has updated parts of the draft RFC 4880bis as implemented by OpenPGP.js v4 and v5. Related changes in v6 are:
  - Drop the `config.v5Keys` flag and corresponding key generation. The flag is replaced by `.v6Keys`, and results in a different key format.
  - The `config.aeadProtect` flag has a different effect than in v5:
    - for private keys, a new encryption mechanism is used;
    - for password-encrypted messages, a new message format is used;
    - when encrypting messages to public keys, the flag is ignored (see https://github.com/openpgpjs/openpgpjs/pull/1678).
   - Add `config.parseAEADEncryptedV4KeysAsLegacy` to allow decrypting AEAD-encrypted v4 keys from OpenPGP.js v5 or older (namely keys generated _without_ `.v5Keys` flag and encrypted with `config.aeadProtect = true`) (https://github.com/openpgpjs/openpgpjs/pull/1672).
  - Add `config.enableParsingV5Entities` to enable parsing support for v5 entities (https://github.com/openpgpjs/openpgpjs/pull/1774 , https://github.com/openpgpjs/openpgpjs/pull/1779)
- Add `config.allowMissingKeyFlags` to bypass the missing key flag check (see https://github.com/openpgpjs/openpgpjs/pull/1677)
- Drop `config.minBytesForWebCrypto`, and always use WebCrypto if available, since there is no longer a performance overhead for small messages.
- Rename EdDSA-related enums following the standardization of new key formats:
  - Drop `enums.publicKey.eddsa` in favour of `enums.publicKey.eddsaLegacy`
  - Rename string value of `enums.curve.ed25519Legacy` to `'ed25519Legacy'` (was: `'ed25519'`)
  - Rename string value of `enums.curve.curve25519Legacy` to `'curve25519Legacy'` (was: `'curve25519'`)
- Rename `config.useIndutnyElliptic` to `.useEllipticFallback`, to reflect the change of underlying library.
- Remove `enums.symmetric.plaintext` (internally unused)
- Rename NIST curves to disambiguate the names with the Brainpool curves (https://github.com/openpgpjs/openpgpjs/pull/1721).:
  - the identifiers `enums.curve.p256`, `.p384`, `.p521` are now marked as `@deprecated` (to be dropped in the main release)
  - the new identifiers are, respectively: `enums.curve.nistP256`, `.nistP384`, `.nistP521`.
  - the corresponding values have been changed from `'p256'`,`'p384'`,`'p521'` to `'nistP256'`, `'nistP384'`, `'nistP521'` (these new values are expected by `generateKey`, for the `options.curve` argument).
- Remove `config.deflateLevel` (https://github.com/openpgpjs/openpgpjs/pull/1717)
- Drop `config.revocationsExpire`, always honor revocation expiration (#1736): the option used to default to false, and ignore revocation expirations. We now honor those expirations, namely match the behavior resulting from setting the option to true.
- Change the default preferred hash algorithm (`config.preferredHashAlgorithm`) to SHA512 (https://github.com/openpgpjs/openpgpjs/pull/1801)

### New API options
- In `openpgp.sign`, `recipientKeys` and `recipientUserIDs` options have been added. These can be used to influence the selection of the hash algorithm via the algorithm preferences of the recipient keys, to ensure that the recipients will support the selected hash algorithm.
  Similarly, when signing+encrypting using `openpgp.encrypt`, the `encryptionKeys` are now used to determine the preferred hash algorithms, instead of the `signingKeys`. (https://github.com/openpgpjs/openpgpjs/pull/1802)

**Full Changelog**: https://github.com/openpgpjs/openpgpjs/compare/v5.11.0...v6.0.0.

For additional context about the changes introduced by OpenPGP.js v6, you can also refer to the changelog of the various prereleases, [starting from v6.0.0-alpha.0](https://github.com/openpgpjs/openpgpjs/releases/tag/v6.0.0-alpha.0).