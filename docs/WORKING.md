# WORKING — Build Record v1

**Built:** December 26, 2026, on the Founder's word: *"Make it working software."*

## What was built

`index.html` — one self-contained page (no libraries, no network calls), the **Working Wall**:

| Shield | Working job (all on-device) |
|---|---|
| Binary Shield — the gate | Link check: parses the address, flags bare-IP hosts, hidden `@` destinations, punycode masks, brand look-alikes (PayPal, Apple, Amazon, banks…), shortener-hidden destinations, deep subdomain chains, non-https. File fingerprint: real SHA-256 via WebCrypto, with compare-against-known (matching / changed). |
| Quantum Shield — the field | Password survey: true entropy from character pool × length, famous-pattern and repetition flags, crack-time estimate at 10¹⁰ guesses/sec. Verdicts in probability words, never certainty. |
| Photonic Shield — the signal path | Message scan (English + Japanese): urgency, prize promises, account threats, strange money movement, embedded links, borrowed authority names, credential asks — weighted into one verdict. |
| Neuromorphic Shield — the learning memory | Lesson weighing: a new lesson needs a named source (unmarked → refused); it is compared with the kept memory (word-overlap + negation direction) — agreement kept, contradiction quarantined for the Founder's own Keep / Throw-away tap. Memory lives in the browser of that device only and is never silently rewritten. |

**The Wall Record:** every verdict of every shield is written once, in plain words, into one record on the page (this device only, clearable by one tap).

**Languages:** one-tap ENGLISH | 日本語 across the whole page.

## Tests

The four shield engines are pure functions inside the page. They were extracted and run headlessly (Node) against 17 cases — good/look-alike/IP/broken/shortened links; weak/short/strong passwords; English and Japanese scam messages and a clean message; refused, quarantined, agreeing, and new lessons.

- First run: 14 passed, 2 failed — a malformed link slipped the gate, and the word "unknown" falsely tripped the negation check ("no" inside "unknown").
- Both faults fixed (address-shape validation at the gate; whole-word negation matching for Latin text).
- **Final run: 17 passed, 0 failed.**

## Honest limits

- The link checker judges a link's **shape**; it cannot see the page at the other end, and says so on its verdict.
- The message checker reads **signs**, not hearts; a clean reading is "no danger signs found," never a promise.
- The password survey assumes an offline attacker at 10¹⁰ guesses/second; real services slow attackers far more.
- The lesson memory is a small on-device notebook, not a trained model — it weighs words against the kept record, exactly as the design duties describe.

*Build record — QUENNE Initiative.*
