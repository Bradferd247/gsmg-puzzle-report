# The GSMG.io Bitcoin Puzzle: A Complete Technical Report

**By: thehomelesshackinbaby**
**Date: November 29, 2026** (first published October 21, 2026; updated with the November campaign; December 7, 2026 update appended)
**Contact for questions or media: mrbeast247@proton.me**

> *Note: No keys of any kind are published in this report — no stage passwords, no private keys, no WIFs. Solved stages are described by method and verified by plaintext hashes only. The final private key is not posted here either.*

---

## Executive Summary

The GSMG.io Bitcoin puzzle is one of the longest-running public cryptocurrency puzzles. **1.25654532 BTC** still sits unclaimed in the prize address as of November 29, 2026 — verified live on-chain on that date.

This report documents an independent investigation conducted October 11 – November 29, 2026. In the first ten days the work:

- Re-audited the entire puzzle **from scratch** — and in doing so **decrypted Phase 3 and Phase 3.2**, correcting two long-standing community errors along the way
- **Solved the 26-symbol cipher** in the Phase 3.2 plaintext (October 20) — a periodic substitution cipher on a period of 15 — recovering the author's own description of the endgame
- Ran a full forensic pass on the puzzle's 14×14 grid image, finding **one deliberately planted marker cell** and **hidden pixel art inside seven white cells**
- Built certified testing oracles for every known win condition and ran **≈11 million decrypt attempts** across the three remaining sealed locks — **zero hits**
- In November, re-audited the whole puzzle a second time from its primary files (no discrepancies), closed the last coverage gaps in the candidate corpus, and — with a second, independent AI working the math — **corrected the record on the creator's 2021 "neighbors" transaction**: its four payments are exactly {d−1, d+1, 2d, d/2}·G (see §4.5)

**Bottom line (updated Dec 7, 2026):** The chain is solved through Phase 3.2, and since December 5 the SalPhaseIon blob and Cosmic Duality have opened too. One lock remains sealed: the final Phase 3.2.2 blob. Every construction the puzzle's own texts suggest has been tested and excluded. The prize is untouched.

---

## 1. The Puzzle

### 1.1 Overview
- **Puzzle:** GSMG.io 5 BTC Puzzle Challenge
- **Prize address:** `1GSMG1JC9wtdSwfwApgj2xcmJPAwx7prBe`
- **Current prize:** 1.25654532 BTC (125,654,532 satoshis)
- **Status:** UNSOLVED — endgame open
- **Author:** Pseudonymous creator
- **Launched:** April 13, 2019

### 1.2 Prize History
The puzzle was originally funded with **5 BTC** on April 13, 2019. The creator announced the reward would halve at every Bitcoin halving:

| Date | Event | Amount Moved |
|------|-------|--------------|
| 2019-04-13 | Initial funding (block 571497) | 5 BTC in |
| 2020-05-11 | First halving (block 630001) | 2.5 BTC out to `17ucy1K9ZUAaoY6JVtM932W9jUp5LXfyHa` |
| 2024-04 | Second halving (block 840725) | 1.25 BTC out to `17ucy1K9ZUAaoY6JVtM932W9jUp5LXfyHa` |
| Present | Remaining prize | **1.25654532 BTC** |

The halving spends exposed the prize address's public key on-chain, which gives every researcher a verification oracle: any candidate private key can be checked against the known public key instantly. Across all 135 transactions on the address, the only outgoing spends are the two halving skims above. Everything else is incoming dust and solver graffiti — 4,858 sats of it since October 21, 2026 alone.

---

## 2. The Solved Chain

On October 18, 2026, a full from-scratch audit re-derived every stage independently. Two stages the community had treated as a wall — Phase 3 and Phase 3.2 — fell, and two errors in the accepted record were corrected.

### 2.1 The grid → `gsmg.io/theseedisplanted`
The puzzle image holds a 14×14 grid. Reading Black+Blue as 1 and White+Yellow as 0 in a counterclockwise spiral from the top-left gives exactly:

```
gsmg.io/theseedisplanted
```

(24 characters, 192 of the grid's 196 bits.) The site it pointed to is dead; it was a "Good job, Neo!" page. Rebuses on the trail lead to a line from Logic's "The Warning" — `theflowerblossomsthroughwhatseemstobeaconcretesurface` — also tested exhaustively as endgame material (see §4).

#### Grid forensics (new, October 2026)
A cell-by-cell extraction of the grid found deliberate anomalies the clean decode hides:

- **Exactly one off-canonical cell**, at row 7, column 4 — a uniform near-white (254,254,254) instead of pure white. In spiral order it is **bit 163**, which lands inside the letter **"n" in "planted."** Read as 0, the message decodes cleanly; read as 1, it corrupts. It is a marker, not data.
- **Hidden pixel art in seven white cells** — (6,6), (6,7), (7,6), (7,7), (7,8), (7,9), (8,6) — drawn in black at 15-pixel sub-resolution (a 5×5 sub-grid per cell), **37 ink sub-blocks** in total. This is the "rabbit's nest." Per-cell ink counts in reading order: **4, 9, 6, 3, 9, 4, 2**.
- **Colour counts:** White 84, Black 87, Blue 15, Yellow 9, plus the one off-white marker.

Every traversal and encoding of the nest's ink (row, column, spiral, boustrophedon, bitstreams, hex, coordinate strings) was tried as password material — see §4. It decodes to no text. The marker and the nest read as pointers, not keys.

### 2.2 Phase 2
- **Password:** the lowercase SHA-256 hex digest of `causality` — in full: `[redacted — stage password]`
- **Plaintext:** 648 bytes, verified with two independent implementations
- Phase 2's decrypted text carries a `# X 2 S H 4 Y 0 Q B 15 #` template line and the still-unparsed fragment `{eps3.4_[in one of the valleys of Phillip]runtime-error.r00., where daughters hit magic keypads}` — mined heavily as candidate material in §4, never resolved into a working construction.

### 2.3 Phase 3 — and two corrections to the record
Phase 3's password is a 227-character concatenation of **seven parts**. The audit established where they actually come from:

> **Correction 1 — the seven parts are on the archived Phase 2 *page* (its HTML), not in the decrypted Phase 2 text,** as the community dossier had it.

> **Correction 2 — `11110` is the decimal digits of JFK's Executive Order 11110 read as binary,** not the Intel i5-750 CPU model it had been attributed to. (The CPU model number coincides; the puzzle's source is the executive order.)

The seven parts:

1. `causality`
2. `Safenet`
3. `Luna`
4. `HSM`
5. `11110`
6. The genesis block coinbase text, reversed and hex-encoded (140 characters), in full: `0x736B6E616220726F662074756F6C69616220646E6F63657320666F206B6E697262206E6F20726F6C6C65636E61684320393030322F6E614A2F33302073656D695420656854`
7. A chess FEN, **after** the forced move the page's riddle specifies: `B5KR/1r5B/2R5/2b1p1p1/2P1k1P1/1p2P2p/1P2P2P/3N1N2 b - - 0 1`

Verification: `sha256` of the concatenation is `[redacted — password hash]`. That digest, fed through OpenSSL's EVP key derivation, decrypts the Phase 3 blob to **4,090 bytes** of fresh riddles.

### 2.4 Phase 3.2
The Phase 3 plaintext's three riddle answers, concatenated and hashed with SHA-256 —

```
jacquefresco + giveitjustonesecond + heisenbergsuncertaintyprinciple
```

— in full, the Phase 3.2 password is `[redacted — stage password]`. It decrypts Phase 3.2 to **2,422 bytes**. Its contents include:

- Matrix-style framing text
- A **149-digit string** that decodes, through a straddling checkerboard (alphabet `FUBCDORA.LETHINGKYMVPS/JQZXW`), to a 91-character phrase: *"IN CASE YOU MANAGE TO CRACK THIS THE PRIVATE KEYS BELONG TO HALF AND BETTER HALF AND THEY ALSO NEED FUNDS TO LIVE"* — the key is split across two blobs, "half and better half." The phrase itself was tested as a password in every form we could construct: zero hits.
- The clue: *"Raising the stakes without extra chances of winning. A fubcd-king & oracle-queen, thingky mvps, on a sad board but as wide as the first one seen"* — a description of the checkerboard's rows and of a board as wide as the 14-cell grid.
- A **1,539-byte section written in 26 symbols** — solved October 20, next section.
- The final Phase 3.2.2 blob (see §3).

### 2.5 The 26-symbol cipher — SOLVED (October 20, 2026)
The 26-symbol section resisted every monoalphabetic attack for a simple reason: **it is a periodic substitution cipher with period 15** — fifteen independent alphabets, one per column modulo 15. The evidence was there in the statistics all along: overall index of coincidence 0.0406 (near-random), but **0.0645 per column at period 15**, and a repeated-trigram spacing GCD of exactly 15.

It fell to heavy simulated annealing (300+ restarts across five language models — English decisive; German, Dutch, Latin and transliterated Russian all produced gibberish) followed by iterated local search. The recovered key re-decodes the stream at **1539/1539 characters**.

The plaintext is an adapted version of the Architect's speech from *The Matrix Reloaded*, rewritten for the puzzle, plus author taunts — it calls the reader a "restless soul," warns "you'll never finish the last task," and signs off "Ciao bella!" Two passages matter more than the rest. The author's own description of the endgame:

> "you will be required to select from over twenty-three ciphers, sixteen encryptions and/or seven intertwined passwords to find the actual private key. Note that also brute forcing might be required."

And one line that took another day to read:

> "what a wise man above hinted at is worth hundred fourty of the investment"

"Hundred fourty" is **140**. Our best-supported reading (October 21): the "wise man above" is **Satoshi**, and the hint is the genesis block's coinbase headline. In the form the puzzle actually invests it — part 6 of the Phase 3 password, the headline reversed and hex-encoded with its `0x` prefix — the string measures **exactly 140 characters**, the only exact 140 in the puzzle. The line is a valuation pointer confirming that ingredient is load-bearing, not a password recipe: 2,695 candidates built from every referent family we could construct (39,845 decrypt attempts) produced zero hits, at the pure-noise padding rate.

The decoded text is **guidance, not a password**: 71 candidates drawn from it, plus a 568-decryption scan for printable plaintext, produced zero hits against every lock.

### 2.6 The recipe, counted
We inventoried the whole puzzle against the author's numbers:

| Class | Author's count | What we can find |
|-------|---------------|------------------|
| Ciphers | "over twenty-three" | 13 confirmed techniques + 3 claimed (Bifid, Vigenère/Beaufort among them) = 16 named — **short**; the rest must be finer variants or interiors of unopened stages |
| Encryptions | "sixteen" | 7 blob/stage locks (Phase 2, 3, 3.2 open; 3.2.2, SalPhaseIon, Cosmic Duality sealed) — sixteen is plausible only counting per-stage KDF/encoding layers |
| Passwords | "seven intertwined" | **Exactly 7** — the Phase-3 parts. The only exact count match in the puzzle |

That exact match drove the largest attacks of the campaign (§4). The seven parts have since been excluded in **every** form we can construct — which means, if the recipe is literal, either the seven are a different set entirely, or the intertwining happens somewhere other than the password step.

---

## 3. The Three Sealed Locks

### 3.1 Door 1: The Final Phase 3.2.2 Blob
- **Location:** Embedded at the end of the Phase 3.2 plaintext, under the "half and better half" framing
- **Blob:** 96 bytes (`Salted__` header + salt + 80 bytes ciphertext)
- **Salt:** `b45a5e3d827593ca`
- **Cipher:** AES-256-CBC, OpenSSL EVP_BytesToKey — tested with both SHA-256 and MD5 digests, in both `sha256(phrase)`-hex and raw-password modes
- **Target:** The prize address

### 3.2 Door 2: The SalPhaseIon Blob
- **Blob:** 96 bytes, salt `3ab585348552415d`, same construction as Door 1
- **The page around it** (1,075 tokens) is only partly decoded. Its structure: a marker block `dbbi`; an 87-character field over the letters a–i; then the page's **only two** confirmed binary (a/b) decodes — `matrixsumlist` and `enter`; a second marker `faed`; a 666-character a–i field; the plaintext `fourfirsthintisyourlastcommand`; and a tail reading `shabefanstoo`.
- The community's readings of `dbbi` (as "yellowblueprimes") and `faed` (as "yinyang") are **guesses, not decodes** — nothing in the page verifies them.
- A widely repeated claim that the 570-character a–i field opens with "BTCSEED" under a 3×3 Bifid square is **impossible**: a Bifid decode over a 3×3 a–i square can only output the letters a–i, and "BTCSEED" contains T and S. One loophole survived the impossibility proof: a larger, keyword-built square could output a full alphabet. That construction was tested on October 21, 2026 — 9×9 and 5×5 keyword Bifid squares, 13 keywords, both fractionation directions, every output also swept as a password through all three locks: **20,412 candidates, 335,340 attempts, zero hits.** The loophole is closed.

### 3.3 Decoy: Cosmic Duality
- **Blob:** 1,328 bytes ciphertext, salt `2d3f6fe06dc950e6`
- **KDF is MD5**, not SHA-256
- A community "decryption" of Cosmic Duality was proven to be a PKCS#7 padding accident. Current evidence decouples it from the prize entirely — including its deliberately planted vanity address `1NULY7DhzuNvSDtPkFzNo6oRTZQWBqXNE9` (1,050 sats, unspent), whose "nul" prefix appears to label the dead end for what it is. Its preimage remains unknown, and it functions as a free offline test oracle: six key constructions, self-tested 6/6.

---

## 4. The Endgame Campaign (October 2026)

### 4.1 Method
Every candidate was tested against all three sealed locks, in both password modes (`sha256(candidate)` as hex, and the candidate raw), under both EVP digests — twelve decrypt attempts per candidate — plus the third-door key constructions. A **hit** required valid padding **and** ≥90% printable plaintext, or a derived key matching the prize address. This strictness matters: random wrong passwords produce valid padding ≈0.39% of the time (≈1/256), and every batch below landed exactly on that rate. There were no near-misses — only noise, measured precisely.

The harness was positive-control verified before the largest runs: the oracles re-derive every known stage password and re-decrypt every opened blob, so a zero is a real zero.

### 4.2 The batches

| Batch | Candidates | Decrypt attempts | Hits |
|-------|-----------|------------------|------|
| Triple-oracle corpus (puzzle vocab, hints, OP_RETURN graffiti, creator-hint phrases) | 214,860 | — | 0 |
| `#`-line template constructions | 36,853 | — | 0 |
| Dictionary attack (SecLists top-10k, NCSC-100k, rockyou-probable top-304k, phrase n-grams, chess×Matrix combos, Latin, Bitcoin history) | 364,337 | — | 0 |
| Final-task batch (marker/count composites, rabbit geometry, plaintext split/merge, non-standard KDF variants) | 8,371 | 107,452 | 0 |
| Rabbit-riddle threads (marker bit-163 constructions; yellow-9/blue-15 composites) | 1,553 | — | 0 |
| Endgame recipe (the 7 parts: all 5,040 permutations × separators × case, all 6- and 5-part ordered subsets, interleavings, recipe numbers affixed) | 341,061 | 4,092,732 | 0 |
| Transformed seven (checkerboard-encoded, reversed, ROT13, Atbash, hashed, hash-chained, FEN-normalised, genesis-text-swapped, zipped) | 121,378 | ≈1,460,000 | 0 |
| Find-the-unlock (160 knight paths over three boards, the eps3.4/Phillip line in all forms incl. T9 keypad, wise-man/140 constructions, all pairs + triples of a 42-item pool) | 46,307 | 555,684 | 0 |
| Weave (both candidate sevens pushed through the solved cipher's own 15 alphabets — forward, inverse, phase-shifted — and woven column-wise) | 27,092 | 325,104 | 0 |
| Assembly (stage password hashes and plaintext bodies assembled in chain order/reverse/all rotations; the full 42-item pool whole; all 77,520 seven-selections of a 20-item core) | 233,312 | 2,799,744 | 0 |
| Bifid loophole closure (keyword-built Bifid squares over the SalPhaseIon a–i fields, all outputs also swept as passwords) | 20,412 | 335,340 | 0 |
| Wise-man/140 families (Satoshi/genesis referents and every constructible "140" reading) | 2,695 | 39,845 | 0 |
| "Firstfourhintsisnyourlastcommand" family (Brad's exact string plus its full variant family: hint/hints, first/four order, "isn" kept/split/corrected, spacings, case) | 488 | 5,856 (+1,200 third-door constructions) | 0 |
| Small-blob coverage gap closure (Nov 24 — every corpus string that had never had a full pass on the two 96-byte blobs) | 251,707 | — | 0 |
| Creator-personal family (Nov 23 — the creator's names, handles, circle, dates and verbatim phrases in every constructible form) | 36,345 | ≈436,140 | 0 |
| Non-standard KDF matrix (Nov 24 — top candidates under every remaining derivation assumption) | 1,904 | 314,256 | 0 |
| Creator-wallet formulations (Nov 29 — strings built from a full sweep of the creator's wallet history) | 3,031 | — | 0 |
| Math-attack family (Nov 29 — see §4.5) | 344 | — | 0 |
| Decentraland NFT #955 strings (Nov 29) | 280 | — | 0 |
| gang.io / archive-dump mining (Nov 29 — every token in a third-party recon dump, incl. live-fetched site assets) | ≈1,300 | — | 0 |
| **Total** | **≈1.71 million unique candidates** | **≈11,000,000** | **0** |

### 4.4 October 21 follow-ups on the cipher itself

Three analyses closed off readings of the solved cipher rather than the locks:

- **Not a single keyed alphabet.** 295 keyed-alphabet constructions (Quagmire I–IV arrangements built from the puzzle's own alphabets, the straddling-checkerboard alphabet first, plus keyword-built alphabets) were run against the 26-symbol stream. The best scored −7.81 per window against the true solution's −4.22 — exactly the wrong-key range. The cipher is genuinely period-15 with fifteen independent alphabets, and no keyed shortcut exists.
- **No seed phrase hides in positional sampling.** Prime-position and non-prime-position extractions of every puzzle text (the 91-phrase, the phase plaintexts, the solved cipher text, the a–i fields), forward and reversed, were tested for BIP39 word segmentation. Not one extraction tiles into BIP39 words, and no 12-word window exists in either half. Every position of every source has now been sampled both ways.
- **Wrong-key gibberish carries no clue.** All 295 wrong-key decodes from the keyed-alphabet batch were mined for hidden words, acrostics, and repeated structure: nothing above chance. The one apparent signal — "islands" where a wrong decode matches the true text — decomposes into shared mappings on the frequent letters e, t, n, d between alphabets built from overlapping letter sets. It is a fact about alphabet overlap, not a message.

### 4.3 What the zeros establish
- **The seven Phase-3 parts are excluded in every form** — plain, reshuffled, subset, interleaved, transformed, woven: over 5.5 million attempts against that single idea alone.
- **The endgame passwords are constructed, not quoted.** A 364,337-word dictionary attack across four corpora and every phrase family the puzzle texts contain found nothing.
- **The marker cell and the rabbit's nest are pointers, not keys.** Every number they yield (163, 9, 15, 37, the ink counts 4-9-6-3-9-4-2) was built into candidates 9,000+ ways. Nothing.
- **The 2026 creator hints are spent.** `{1,4,21}` extracts "IAC" and "IN MANAGE FUNDS" from the 91-phrase and "die" from the 765-character field; prime positions of the 91-phrase yield a string that rearranges to "TRANSACTION" plus leftovers. All tested, all zero. "Squares and a rabbit" maps onto the same exhausted ground.
- Bogus "SOLVED" claims circulating in 2026 were checked against the chain and debunked; the prize has not moved.

### 4.5 November 2026 — second audit, a math correction, and the last gaps closed

- **Mistake-hunt re-audit (November 28).** The entire puzzle was re-derived a second time from its primary files — grid, phase chain, cipher, soup decodes, oracles, candidate ledger. No discrepancies: the zeros in §4.2 are real zeros, not harness errors.
- **The "neighbors" transaction, corrected (November 29).** A second, independent AI, invited in under the author's standing outreach practice, worked the creator's 2021 OP_RETURN transaction ("GSMG.io neighbors, half and double") math-first. Its four payment addresses are exactly **{d−1, d+1, 2d, d/2}·G** relative to the prize key. The fourth address had previously been written off as a dead end on the reasoning that a point cannot be halved from the public key alone; that reasoning was wrong — since 2 is invertible modulo the curve order, P/2 *is* computable from the pubkey. The payment set is complete, and the five family addresses are now the first check to run if any blob ever opens. The same review proved the blob key-split ("half and better half") cannot be tested offline at all — there is no shortcut around the passwords.
- **Creator's wallet, fully swept (November 29).** All 30 transactions on the creator's wallet were catalogued: dust, OP_RETURN graffiti (including a 600-sat "Yes" in June 2025), and the halving skim. Strings built from that history (3,031 candidates) tested zero.
- **Blob-combine and the last KDF assumption (November 24).** Candidates formed by combining the two small blobs' material, and a 314,256-attempt pass over every remaining non-standard key-derivation variant, both closed at zero. With the small-blob coverage gap (251,707 strings) also closed, every string on disk has now faced every lock in every mode.
- **Two outside leads, checked and closed (November 29).** The creator's Decentraland NFT ("gsmg.io magic puzzle piece #955") contributed 280 candidates — zero. A third-party recon dump of gang.io/gsmg.io contributed ≈1,300 more — every probed path on the live site is a 404, the one real asset it named (`/img/follow_the_white_rabbit.png`) is the site's mascot art with a clean file structure, and the `/puzzle` image is byte-identical to the copy already on file.

---

## 5. Open Questions

1. **The "wise man above" line — read, with one caveat.** Best-supported reading: Satoshi and the genesis headline, with 140 being the exact character length of the headline in its invested form (Phase 3 part 6). It fits exactly and nothing else in the puzzle measures 140 — but a fit is not a proof, and the reading earns no password: the family built from it is tested and excluded (§4.2).
2. **If "seven intertwined passwords" is literal, which seven?** Not the Phase-3 parts in any form, and not the riddle-answer set either — both are excluded. Either a set nobody has assembled, or the intertwining happens at a different step of the chain than the password.
3. **SalPhaseIon beyond the Bifid family.** With the keyword-square loophole closed (October 21), no named decode family remains untested on that page; what is left is whatever construction nobody has thought to name yet.
4. **Where are the other seven-plus ciphers?** The inventory finds 16 named techniques against the author's "over twenty-three." The missing ones presumably live inside the sealed stages.
5. **A genuinely new creator hint.** Every previous breakthrough — the audit, the cipher — came from material that was already public but misread. The next one likely will too.

---


## Update — December 7, 2026

Two of the three sealed locks have opened since this report was written. Only one remains.

### SalPhaseIon blob (Door 2) — OPENED December 5, 2026
Opened with the five soup tokens concatenated raw, no separators, under EVP_BytesToKey MD5, AES-256-CBC. Plaintext is 79 bytes, SHA-256 `1449a2178eea7c0e3fabac8c1ad2afa294be4fc1800c594a025a056e88c626bf`, verified against two independent public anchors. It is an intermediate (called "Chain1"), **not** the prize key: no reading of it derives the prize or a neighbour key. Its last 15 bytes are the "chain4" tail. Why it was missed for so long: the raw concatenated form had only ever been swept in sha256-hex form; raw+MD5 was the winning cell.

### Cosmic Duality — DECRYPTED December 5, 2026
Decrypted by XORing the SHA-256 digests of the seven SalPhaseIon tokens in order, used as a raw 32-byte password under EVP-MD5. Plaintext is 1,327 bytes of high-entropy binary, SHA-256 `4f7a1e4efe4bf6c5581e32505c019657cb7b030e90232d33f011aca6a5e9c081`, matching the published hash. Its interpretation is still open: one public reading (a 103×103 bit matrix, row/column sums) was tested and does not hold up. It does not open the remaining blob or the prize. Note: a different, unverified XOR key circulates from a December 2025 claim — it is a different construction and is not the one used here.

### What remains
One lock: the final Phase 3.2.2 blob (322). Its password is not published in any reachable source. Since December 5, thousands more candidates have been tested against it across new families — wallet OP_RETURN scripts, abacus/counting readings, plaintext-vocabulary mining, signature halves as passwords — zero hits, controls passing throughout. The rig re-opens Blob A and re-decrypts Cosmic Duality before any 322 attempt counts.

**Prize status verified live December 7, 2026:** 1.25659880 BTC, 139 transactions, unspent, at `1GSMG1JC9wtdSwfwApgj2xcmJPAwx7prBe`.

## 6. Verification

**Prize status verified live:** November 29, 2026, via mempool.space
**Address:** `1GSMG1JC9wtdSwfwApgj2xcmJPAwx7prBe`
**Balance:** 125,654,532 satoshis (1.25654532 BTC), 135 transactions
**Status:** Unspent. The only outgoing transactions in its history are the two halving skims.

---

## Contact

**thehomelesshackinbaby**
For questions about this report or media inquiries: **mrbeast247@proton.me**

---

*This report will be updated as the investigation continues. The testing rig remains ready to check any new candidate against all three locks instantly.*

*Private keys are intentionally omitted from this document. Do not trust any "solution" that does not correspond to on-chain movement of the prize funds.*
