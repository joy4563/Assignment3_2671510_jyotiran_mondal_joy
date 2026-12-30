# Assignment 3: Zero-Knowledge Proofs and Oblivious Transfer in Federated Learning

FedAvg over 8 simulated clients on scikit-learn **Digits** (1,797 images, 10 classes; offline),
with a from-scratch ZKP range proof and 1-out-of-10 Oblivious Transfer.
Research/teaching prototype, **not** production cryptography.

## Reproduce
```bash
pip install -r requirements.txt
python -m tests.test_protocols      # ZKP and OT tests
python main.py                      # all experiments + plots, about 17 min on one CPU core
```
Data split and partition are seeded. Cryptographic randomness is not seeded, and timings depend on the machine.

## Layout
| File | Contents |
|---|---|
| `src/group.py` | 2048-bit / 256-bit-order Schnorr group derived from a public seed, Pedersen commitments |
| `src/zkp.py` | OR-proofs for bits, range proof, Schnorr proof |
| `src/ot.py` | Naor-Pinkas style 1-of-N OT |
| `src/fl.py` | Data, non-IID split, training, masked verifiable aggregation |
| `src/attacks.py` | Malicious-update tests |
| `results/` | `metrics.csv`, `attacks.csv`, per-round JSON, plots |

## Setup
- Features: 8x8 image pooled to 4x4 (a fixed public transform) plus bias.
- Model: one-vs-rest logistic regression, 10 heads x 17 = 170 parameters. Each head is one "class slice".
- Split: Dirichlet(0.5) non-IID, 75/25 train/test. 12 rounds, 10 local epochs, lr 2.0.
- Aggregation is a **uniform** mean over clients (not weighted by sample count), so no client reveals its data size.
- Update is fixed point: `round(32 * delta)`, clipped to [-64, 63], i.e. each coordinate within about +/-2.

## Protocol
**ZKP (per client, per round)**
1. Split each shifted coordinate into 7 bits; commit to each with `C = g^b h^r`.
2. Prove each commitment opens to 0 or 1 (CDS OR-proof, Fiat-Shamir). The context binds round, client, coordinate and bit.
3. The server rebuilds the coordinate commitment from the bit commitments, which enforces the range
   (L-infinity bound, hence L2 <= 2*sqrt(170)).
4. A trusted dealer gives accepted clients zero-sum masks and publishes mask commitments.
5. Clients send `y = x + m`, `s = r + n (mod q)`. The server checks `g^y h^s == C * M` per coordinate.
   A failing client is dropped and masks are redrawn.
6. Summing `y` cancels the masks. The server learns the aggregate, not individual updates.

**OT (FedAvg + ZKP + OT)**
- Each client privately picks 3 of 10 class slices, among the 6 classes it holds most, and fetches them with three 1-of-10 OTs.
- It trains only those heads. The other coordinates of its upload are zero and are hidden by the masks.
- A committed 0/1 indicator vector (with a Schnorr proof that it sums to 3) lets the server learn only
  *how many* clients trained each class, which it needs for averaging.

## Security assumptions
- Discrete log / DH hardness; SHA-256 as a random oracle.
- The dealer is honest and does not collude with the server. It never sees updates.
- At least 2 accepted clients. With very few, the aggregate itself leaks a lot.
- Server is honest-but-curious and runs the protocol correctly.
- OT: `PK0` is uniform for every choice (perfect receiver privacy). Sender privacy is computational
  (the receiver knows the secret key for only one slot).

## Results (round 12)
| Method | Acc | P macro | R macro | F1 macro | F1 weighted |
|---|---|---|---|---|---|
| FedAvg | 0.798 | 0.805 | 0.799 | 0.791 | 0.791 |
| FedAvg + ZKP | 0.798 | 0.805 | 0.799 | 0.791 | 0.791 |
| FedAvg + ZKP + OT | 0.827 | 0.824 | 0.826 | 0.822 | 0.823 |
| FedAvg, 2/8 malicious | 0.100 | 0.010 | 0.100 | 0.018 | 0.018 |
| FedAvg + ZKP, 2/8 malicious | 0.807 | 0.804 | 0.808 | 0.800 | 0.800 |

Weighted precision and recall are in `results/metrics.csv`.

| Overhead per round (all 8 clients) | FedAvg | +ZKP | +ZKP+OT |
|---|---|---|---|
| Proof generation (s) | 0 | 5.17 | 5.09 |
| Verification (s) | 0 | 11.26 | 11.02 |
| Masking and check (s) | 0 | 0.33 | 0.34 |
| OT (s) | 0 | 0 | 0.11 |
| Proof size (KB) | 0 | 3570 | 3600 |
| Masked upload (KB) | 5.3 | 85 | 90 |
| Model download incl. OT (KB) | 10.6 | 10.6 | 51.4 |

Sizes are computed from fixed element widths, not measured on a network.

| Invalid-update test (20 trials each) | Rejected |
|---|---|
| Honest update (false rejects) | 0/20 |
| Out-of-bound update (x50) | 20/20 |
| Non-bit commitment | 20/20 |
| Forged proof | 20/20 |
| Replayed proof | 20/20 |
| Substituted update after proving | 20/20 |
| In-bound sign flip | **0/20** |

In the FL attack run (2 clients upload -50x their update) all 24 malicious uploads were rejected.

![accuracy](results/accuracy.png)
![f1](results/f1_macro.png)
![overhead](results/overhead.png)
![rejection](results/rejection.png)

## Discussion and limitations
- ZKP does not change accuracy for honest clients (identical to plain FedAvg). Its cost is time and bandwidth.
- The higher accuracy with OT comes from **training only on classes a client mostly holds**, not from
  cryptography. It is a single seed, so treat the gap with caution.
- A range proof bounds update size only. Poisoning inside the bound passes.
- The proof does not show that the update came from honest training, or that unselected heads are zero.
- The server does not enforce the limit of 3 OTs per client in this simulation.
- Communication is simulated in one process; code is not constant-time.
- Hyperparameters were chosen by hand with a quick check on a different split seed of the same dataset.
- A linear model on 16 features is deliberately small to keep proofs affordable
  (centralised logistic regression reaches about 0.90).
