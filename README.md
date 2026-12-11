# weak-randomness-paper```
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
| `test_demos.py` | 12 unit tests for both demos |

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


