# thehomelesshackinbaby

## My Story

My name is Brad. For three years, I was homeless on the streets of Vancouver.

While I was out there fighting to survive, I spent hours — sometimes entire days — nerding out on the GSMG Bitcoin puzzle. I'd be sitting somewhere with my phone, working through ciphers and chasing leads, while in the background thieves were breaking into cars and people were dying all around me from COVID and fentanyl.

I survived because I never touched the fent. That was the line I wouldn't cross. I ate out of garbage bins. When I got lucky and found something sellable in the bins, I'd head down to East Hastings and hustle it — turn binned merch into enough to keep going another day.

That's where the handle comes from. thehomelesshackinbaby. It's not a joke. It's what I was.

The puzzle kept my mind alive when everything else was trying to kill me. While the streets were chaos, I had this one thing that made sense — a problem with an answer, a lock with a key. Something I could work on that nobody could take from me.

I'm still here. I'm still working on it.

— Brad
*thehomelesshackinbaby*

For questions or media: mrbeast247@proton.me

---

## The Investigation

**Full report: [The GSMG.io Bitcoin Puzzle — A Complete Technical Report](gsmg-puzzle-report.md)**

Status as of **December 7, 2026**:

- The chain is **solved through Phase 3.2**. A from-scratch audit (Oct 18) decrypted Phase 3 and Phase 3.2 and corrected two community errors: the seven Phase-3 password parts come from the archived Phase 2 *page*, and `11110` is the digits of JFK's Executive Order 11110 — not a CPU model.
- The **26-symbol cipher is solved** (Oct 20): a periodic substitution cipher, period 15. Its plaintext is an adapted Architect speech containing the author's own endgame recipe — *"select from over twenty-three ciphers, sixteen encryptions and/or seven intertwined passwords"* — and a line about a "wise man above" and the number 140, since read as a pointer to the genesis-block ingredient: in its invested form that string measures exactly 140 characters.
- Grid forensics found **one planted marker cell** (spiral bit 163, the "n" in "planted") and **hidden pixel art in seven white cells** — the rabbit's nest.
- **December 5, 2026: two more locks opened.** The **SalPhaseIon blob** opened (five soup tokens concatenated raw, EVP-MD5 — a 79-byte intermediate, not the prize key) and **Cosmic Duality** decrypted (XOR of the seven token digests as a raw 32-byte password, EVP-MD5 — 1,327 bytes of binary, interpretation still open). **One lock remains sealed: the final Phase 3.2.2 blob (322).** Its password is not published in any reachable source.
- October 21 closed the last named side angles: the SalPhaseIon keyword-Bifid loophole (20,412 candidates, zero), the "wise man / 140" family (zero — the line reads as guidance, not a password), the single-keyed-alphabet theory of the cipher (295 constructions, zero), prime/non-prime positional sampling for a hidden seed phrase (no BIP39 tiling in either half), and the "Firstfourhintsisnyourlastcommand" family (488 candidates, miss on every lock). The wrong-key gibberish from the cipher was also mined for hidden clues — it carries none.
- November closed the coverage gaps and corrected the record: a second from-scratch re-audit (Nov 28) found no discrepancies; the last 251,707 corpus strings got their full pass on the two small blobs (zero); the creator-personal family (36,345 candidates) and the non-standard-KDF matrix (314,256 attempts) closed at zero; and a second AI's math-first attack (Nov 29) proved the creator's 2021 "neighbors" payments are exactly {d−1, d+1, 2d, d/2}·G — the fourth address **is** the halved point, computable from the public key alone, correcting the earlier dead-end reading.
- December 7: thousands more candidates tested against blob 322 across new families — wallet OP_RETURN scripts, abacus/counting readings, plaintext-vocabulary mining, signature halves as passwords — zero hits. No keys of any kind are published in this repo.
- The prize — **1.25659880 BTC** at `1GSMG1JC9wtdSwfwApgj2xcmJPAwx7prBe` — is verified unspent, 139 transactions, December 7, 2026.

The hunt continues. The rig is ready for the next real lead.

---

## Support the hunt

If this work is worth something to you, donations keep it going:

**Bitcoin:** `1A9TfJq4SXErctfxCacyYRv2ANWSdC9jHG`
