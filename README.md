```
╔══════════════════════════════════════════════════════════╗
║                                                          ║
║★ ~ ✧  W E A K   R A N D O M N E S S   D E M O S  ✧ ~ ★ ║
║                                                          ║
╚══════════════════════════════════════════════════════════╝
```

# ✦ Weak randomness demos (lab use only) ✦

Two small demonstrations hands-on demonstration of the
weak-randomness research paper. Standard library only, Python 3.10+.

| File | What it shows | Framework code |
| --- | --- | --- |
| `demo_a.py` | ECDSA private key recovered from two signatures that share a nonce | D1 code D (state or nonce reused) |
| `demo_b.py` | Fake RSA key recovered by trying every seed of a small seed space | D1 code C (weak generator or tiny seed space) |
| `test_demos.py` | 12 unit tests for both demos | n/a |

~ * ~ * ~ * ~ * ~ * ~ * ~ * ~ * ~ * ~ * ~ * ~ * ~ * ~

## ✦ Run ✦

```
python3 demo_a_nonce_reuse.py
python3 demo_b_seed_bruteforce.py   # about 1 to 2 minutes
python3 -m unittest -v test_demos
```

~ * ~ * ~ * ~ * ~ * ~ * ~ * ~ * ~ * ~ * ~ * ~ * ~ * ~

## ✦ Instructions & Limits ✦

Run these in a virtual machine or other isolated lab environment. The demos
only use keys they generate themselves. Do not adapt them to real keys,
wallets or hosts.


## ✦ Related work ✦

Public repositories that cover similar ground. I have read through these repositories and used them as points of reference for my demo code

| Repository | What's inside it | Compare with |
| --- | --- | --- |
| [tintinweb/ecdsa-private-key-recovery](https://github.com/tintinweb/ecdsa-private-key-recovery) | Recovers ECDSA and DSA keys from two signatures sharing a nonce (identical `r`). Includes a library, tests and Bitcoin blockchain tools | Demo A |
| [bytemare/ecdsa-keyrec](https://github.com/bytemare/ecdsa-keyrec) | Command-line script for the same attack, reading PEM keys and base64 signatures | Demo A |
| [pcaversaccio/ecdsa-nonce-reuse-attack](https://github.com/pcaversaccio/ecdsa-nonce-reuse-attack) | `recover_private_key` for secp256k1, with the algebra and RFC 6979 in the README | Demo A, defences |
| [badkeys/badkeys](https://github.com/badkeys/badkeys) | Checks public keys against known weaknesses and a blocklist (beta). Can scan hosts: never use that on anything you do not own | Case 2 |
| [RsaCtfTool](https://github.com/RsaCtfTool/RsaCtfTool) | Many RSA attacks, including common factors across keys. README says it moved from GPLv3 to MIT | Case 2 |
| [untwister](https://github.com/hyprwired/untwister) | Recovers PRNG seeds from observed output (MT19937, glibc, PHP, Ruby, Java, .NET), with a timestamp-seed mode | Demo B |
| [anneouyang/MT19937](https://github.com/anneouyang/MT19937) | Cryptopals 21 to 23: cracks a seed by trying every timestamp in a window, then clones the generator | Demo B |

Notes:

- tintinweb's tools list real Bitcoin addresses with recovered keys. I Cite it for
  its method only. This project never uses any real person's key.

- pcaversaccio's formula gives the same result as Demo A's two-step method. Its
  README calls `r` "G*k"; precisely, `r` is the x-coordinate of `k*G`.

Paper: Jacquot and Donnet, "Oops... I Did It Again. I Reused my Nonce"
(<https://orbi.uliege.be/bitstream/2268/339407/1/paper.pdf>).


~ * ~ * ~ * ~ * ~ * ~ * ~ * ~ * ~ * ~ * ~ * ~ * ~ * ~

## ✦ License ✦

MIT. See the LICENSE file.
