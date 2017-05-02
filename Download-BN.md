# Version 3.2.0

### WARNING
These binaries are provided for your convenience. We cannot and do not guarantee that they will not lose your money or compromise your privacy. You are free to inspect the source code and build it yourself. **By downloading a binary copy of BN you accept all responsibility for its use and behavior.**

### Download
Each download is a single executable file.

| OS | File | Bytes |
|----|------|-------|
|![linux](https://github.com/libbitcoin/libbitcoin-node/wiki/linux.png) | [`bn-linux-x64`](https://github.com/libbitcoin/libbitcoin-node/releases/download/v3.2.0/bn-linux-x64) | `3,612,040` |
|![osx](https://github.com/libbitcoin/libbitcoin-node/wiki/osx.png) | [`bn-osx-x64`](https://github.com/libbitcoin/libbitcoin-node/releases/download/v3.2.0/bn-osx-x64) | `4,933,672` |
|![windows](https://github.com/libbitcoin/libbitcoin-node/wiki/windows.png) | [`bn-windows-x64.exe`](https://github.com/libbitcoin/libbitcoin-node/releases/download/v3.2.0/bn-windows-x64.exe) | `4,485,120` |

### Integrity Validation
Validate the integrity of the download by calculating a SHA-256 hash of the file and comparing the result to that in the signed message below. If you do not have a previously verified version of [BX](https://github.com/libbitcoin/libbitcoin-explorer/wiki) you can use any local or online [hash computer](http://onlinemd5.com) to calculate the hash values.

```
-----BEGIN PGP SIGNED MESSAGE-----
Hash: SHA256

# Bitcoin Node v3.2.0

$ bx base16-encode < bn-linux-x64 | bx sha256
73679c5782ca8f599d33e884754d28a9413424530f8778d0468b81343168d7d9

$ bx base16-encode < bn-osx-x64 | bx sha256
8784a3166af86a09471fe2a395a38cf5d0ea18b641c2f78bf940ff22615f869c

$ bx base16-encode < bn-windows-x64.exe | bx sha256
d00aeabe6d134d4637b1b0da47ea7d611cfc3d727e388219f91893956ec78d49

-----BEGIN PGP SIGNATURE-----
Version: GnuPG v2.0.22 (GNU/Linux)

iQEcBAEBCAAGBQJZCM0OAAoJEDzYwH8LXOFOlLcH/A/xIpYBdBphDvThkrLKPoqS
9jOkaWDD984StbO3qT0YGfUzPwnmy7ufRRwonwNVqWZW7VZEMjOfypPp8FcIYYTl
dDWQPXGBzkKkxsCq3xmKfeZTh/9dz9ckAkY0i/9wL695RvZ40ZWmcHE36crwAcSS
2dNoolx9TUghpJI+wlgpCjA5Y+kSaJCKnhfYOn1KvFzoletO8fuNArBQKxjxbZG6
VTm8LncQWnpCInUmnFMrczK6Lyg3dmAu9RTwL45nGuz/5MigzSbQbDiDbvw7Hweq
rocW5TCQyA7u3m56FjgxMQvVhlhLsF5K/JmAPI/lipXlBwaWXTNJ1XrO4LKZTR0=
=MNxv
-----END PGP SIGNATURE-----
```

### Origin Validation
Validate the origin of the download by verifying the [PGP signature](http://en.wikipedia.org/wiki/Pretty_Good_Privacy) on the message containing the hashes (above). The message was signed by [evoskuil](https://twitter.com/evoskuil), which can be verified using the following public key. See also the [MIT Public Key Server](https://pgp.mit.edu/pks/lookup?op=get&search=0x3CD8C07F0B5CE14E).

```
-----BEGIN PGP PUBLIC KEY BLOCK-----
Version: GnuPG v1.4.14 (GNU/Linux)

mQENBFLWPEoBCACfsNbsREA7RMRZmMD/a4eG2GYUlfjSjqI8d49tBhUTzM29hJ7F
gKbhNa62MFxUV3BA7Gg7t3JJj3zTXDzTg9FQVCZVlw1BlLPGTA6yYf5tQEY8h/z9
1wsoHDV9DQUl1ElpqaAYdMzdk6x1fuKQyP6kxKevtSO3BOkIrypJ7REeRlvOeHXb
WxeL+Ih07mvBCXG86SmEFYAGPmq5/0yIICc4cMNvh/Cf2BRI+9s40n2lCX9YIecF
rVxdtBZ3QWiOF2oRFBKplfuTPOUFker+owQgFFsFiRmgjLOtMOZkeGH8ctLT0zWn
CRVWvXwNkU3lueEp/uMPQdtVpBZFGL7DAgPvABEBAAG0H0VyaWMgVm9za3VpbCA8
ZXJpY0B2b3NrdWlsLm9yZz6JAT8EEwECACkFAlLWPEoCGw8FCQs2vfYHCwkIBwMC
AQYVCAIJCgsEFgIDAQIeAQIXgAAKCRA82MB/C1zhTjXqB/9K1EPQ/wt+Yd0bEjfd
YjO8Wb5cHAU14Lo7ElDV3JY/wGtZV9lELEJZyIIKTJ/FWJMt0fpPsnzkHh4XTbC9
cM6U0ujMVb2u+MbdaEpEvlsMomJtBzFehwLu+RcQlftPYKpPwMLT8NNJcBQbUJKP
/Ko5F5SlOGa/cEkWbKStiI6BDH9d2oOGMnULvSll4RryqQON2VVU5+gB+ebBUZPS
32HBPxGNrAbiBm5qPFEO6CHqFld7QHhRc3uO/33rzGZBxcuq7BdNr/3p6TfVK59d
tJ/XzF/74qCF2pEDedGGEr6dwYGMgeZNLapclCbfTnHJhYWzDuwMfR/1X4nwRCCM
0Ud0
=xE34
-----END PGP PUBLIC KEY BLOCK-----
```