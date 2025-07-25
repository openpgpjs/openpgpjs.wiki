> **NB: the information on this page refers to a security audit covering a very old version of the library, and it should not be considered relevant for the current supported versions.**


***

OpenPGP.js has received a first complete audit of its codebase conducted by [Cure53](https://cure53.de/). The audit started in Feb 2014 and was sponsored by the [Open Technology Fund (RFA)](https://www.opentechfund.org/). The penetration test yielded an
overall of 26 issues. Among these findings, Cure53 has classified 12 as vulnerabilities, with 2 issues rated ‘critical’ in regards to their severity.

The complete report is available at: [https://cure53.de/pentest-report_openpgpjs.pdf](https://cure53.de/pentest-report_openpgpjs.pdf)

With [release v0.5.0](https://github.com/openpgpjs/openpgpjs/releases/tag/v0.5.0) all critical, high and medium issues have been fixed. In the following we list all issues with their status and reference to GitHub commits if available.

### Fixed issues

* OP-01-009 Cleartext Messages Spoofing by Lax Armor Headers parsing (Critical) ([329c92bc73](https://github.com/openpgpjs/openpgpjs/commit/329c92bc7375b8e1602637104915ae7596fcd16a))
* OP-01-015 EME-PKCS1-v1_5 padding uses Math.random() (Critical) ([e1fcc51d0e](https://github.com/openpgpjs/openpgpjs/commit/e1fcc51d0eeacead3d5e2f9ae8cd0d448755fe02))
* OP-01-019 Cleartext Message Spoofing in Armor Headers (Critical) ([93ca8b62fe](https://github.com/openpgpjs/openpgpjs/commit/93ca8b62fe04f6942966acae43efdd8e76df4b78))
* OP-01-025 EME-PKCS1-v1_5 Error Handling in RSA Decryption (High) ([ed13502dc2](https://github.com/openpgpjs/openpgpjs/commit/ed13502dc23e03fea0729672f7548067b4490b7f))
* OP-01-026 Errors in EMSA-PKCS1-v1_5 decoding routine (High) ([357d49f7e9](https://github.com/openpgpjs/openpgpjs/commit/357d49f7e9fa3268bf39fdda5a45feba898dfd68))
* OP-01-005 Side-channel leak in RSA decryption (High) ([9f23c6a891](https://github.com/openpgpjs/openpgpjs/commit/9f23c6a8919aedeadb14f8fe7c7ea4ec9c6f8675))
* OP-01-011 Error suppression in UTF-8 decoding function (Medium) ([28e7a80eba](https://github.com/openpgpjs/openpgpjs/commit/28e7a80ebabae5c6d6bbf93d33911f99414583bc))
* OP-01-020 Missing check in DSA signature generation (Medium) ([04680a67cd](https://github.com/openpgpjs/openpgpjs/commit/04680a67cd904abcb4c0e4332d59d763d45d4c80))
* OP-01-006 Generated keys have no stored algorithm preference (Medium) ([1c818f2410](https://github.com/openpgpjs/openpgpjs/commit/1c818f2410bb098299d41006b41b0099f3daebe1))
* OP-01-008 Algorithm Preferences ignored upon Decryption (Medium) ([3b9676f2e9](https://github.com/openpgpjs/openpgpjs/commit/3b9676f2e9a4984d7607a8552d884dd2365478b2))
* OP-01-024 Random Range Bias in DSA/Elgamal (Low) ([3f626f4bfb](https://github.com/openpgpjs/openpgpjs/commit/3f626f4bfb23426dc6a5b4d6902ccdb6a95b1eda))
* OP-01-018 Suggested improvement in RSA signature verification (Low) ([357d49f7e9](https://github.com/openpgpjs/openpgpjs/commit/357d49f7e9fa3268bf39fdda5a45feba898dfd68))
* OP-01-001 Type confusion in crypto.random.RandomBuffer (Low) ([4d96089f72](https://github.com/openpgpjs/openpgpjs/commit/4d96089f72fb2b604d48d3001a4a7bb16901fc25))
* OP-01-002 Math.random() usage in dead Code Branch (Low) ([1acf1cff9a](https://github.com/openpgpjs/openpgpjs/commit/1acf1cff9ae1036bf419c96f27f333b98a8650c1))
* OP-01-003 Suggested Code Enforcement of RandomBuffer (Low) ([b9c597a41a](https://github.com/openpgpjs/openpgpjs/commit/b9c597a41a9ad7459d124208ea0ee2ca323e71e3))
* OP-01-010 Invalid Armor Checksum Validation (Low) ([e8ef355604](https://github.com/openpgpjs/openpgpjs/commit/e8ef355604bd1ff5797f64b20b50a62bb33abe45))
* OP-01-007 Algorithm Preferences ignored upon Encryption (Low) ([22e4540ed9](https://github.com/openpgpjs/openpgpjs/commit/22e4540ed9b87c7dd25be048f56d8b6c4fcbced9))


### Open issues

* OP-01-014 RSA Key Generation: Seeds are not destroyed (Low)
* OP-01-004 Inconsistent Bit Length of RSA Keys (Low) (proposed solution would drop performance of key generation by 60%)
* OP-01-012 RNG Bias in RSA Key Generation (Low)
* OP-01-013 RSA Key Gen.: Miller-Rabin-Test not conform with FIPS 186-4 (Low)
* OP-01-016 Comments on Javascript Code Quality (Low)
* OP-01-017 Consider to substitute the SHA module (Low)
* OP-01-021 Silent error handling in various places (Low)
* OP-01-022 Possible Optimization in RSA Supplemental Parameters (Low)
* OP-01-023 Recommendation to avoid logging of Private Keys (Low)
* OP-01-027 No check of armor type when de-armoring signed messages (Low)
* OP-01-028 Inconsistent documentation of PublicKey.read (Low)
* OP-01-029 Insufficient input validation in parsing packets (Low)
* OP-01-030 Insufficient validation in parsing public keys (Low)
* OP-01-031 Insufficient Validation in parsing PK-encrypted Session Keys (Low)
* OP-01-032 Inconsistent documentation of SymEncryptedSessionKey.read (Low)
* OP-01-033 Insufficient Validation for symmetrically Encrypted Session Keys (Low)
* OP-01-034 Insufficient Validation in Parsing One Pass Signatures (Low)
* OP-01-035 Insufficient Input Validation in Parsing Literals (Low)
* OP-01-036 Special “for your eyes only” Directive Ignored (Low)


The OpenPGP.js team would like to thank Cure53 for the audit and Open Technology Fund for sponsoring this event.