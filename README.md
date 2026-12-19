# Computational Theory: SHA-256

SHA-256 is the hash function behind TLS certificates, Git and Bitcoin. This repository holds my work for the Computational Theory module: the notebook `problems.ipynb` builds SHA-256 in Python and NumPy directly from the standard, [FIPS 180-4](https://doi.org/10.6028/NIST.FIPS.180-4), rather than calling a library, and checks each step against the standard, NIST's worked examples and Python's `hashlib`.

## Repository structure

```
computationaltheory/
├── data/
│   ├── abc.txt            # 3-byte test message "abc"
│   ├── empty.txt          # 0-byte message, padding only
│   └── one-two-eight.txt  # 128 bytes, an exact multiple of the block size
├── .gitattributes         # keeps data/ byte-for-byte (no line-ending changes)
├── .gitignore             # excludes .venv/ and notebook checkpoints
├── AGENTS.md              # AI-use guidance from the module
├── README.md              # this file
├── problems.ipynb         # the six problems, conclusion and references
└── requirements.txt       # Python packages: NumPy and Jupyter Notebook
```

Progress on each problem is tracked in the [Issues tab](https://github.com/MartyHughes1/computationaltheory/issues).

## Problems

### Problem 1: Representing SHA-256 Data

Sets up how SHA-256's data is held in Python: 32-bit words as `np.uint32`, fixed-length sequences as NumPy arrays, messages as `bytes`, 512-bit blocks read big-endian with `np.frombuffer(..., dtype=">u4")`, and the 256-bit digest (FIPS 180-4 Sections 1, 3 and 5.2.1). Tests check that addition wraps at 2³², that byte order is big-endian, and that a known digest converts to words and back.

### Problem 2: SHA-256 Bitwise Operations

Implements the helpers `SHR` and `ROTR` (Section 3.2) and the six functions `Ch`, `Maj`, `Sigma0`, `Sigma1`, `sigma0` and `sigma1` (Section 4.1.2, equations 4.2–4.7). Each is tested on all-zero and all-one words and on a hand-worked example.

### Problem 3: Generating the SHA-256 Constants

Generates the 64 constants `K` (Section 4.2.2) from the first 64 primes, using `primes(n)`, `np.cbrt`, the fractional parts and a conversion to 32-bit integers. All 64 values are checked against the table in the standard.

### Problem 4: Padding and Parsing Messages

Implements `pad(msg)` (Section 5.1.1) and the generator `block_parse(msg)` (Section 5.2.1), which yields each block as sixteen 32-bit words. Tested at the padding boundaries (lengths 0, 55, 56, 64 and 128) and on the files in `data/`.

### Problem 5: The SHA-256 Compression Function

Builds the initial hash value `H0` from square roots of primes (Section 5.3.3), then `message_schedule`, `rounds` and `compress` (Section 6.2.2). The working variables after rounds 0 and 63, and the hash after one and two blocks, are checked against NIST's worked examples.

### Problem 6: Complete SHA-256

Combines the earlier problems into `sha256(msg)`, which returns the 64-character hex digest (Section 6.2). Tested against `hashlib` on empty, ASCII and non-ASCII messages, at the padding boundaries, and on the one-million-byte test vector.

### Conclusion

Demonstrates a length-extension attack using `compress`, explains why HMAC exists, compares SHA-256 with SHA-3, and describes where SHA-256 is used in practice.

## Getting started

Requires Python 3.11 or later.

### Clone and run

```bash
git clone https://github.com/MartyHughes1/computationaltheory
cd computationaltheory
pip install -r requirements.txt
jupyter notebook problems.ipynb
```

To keep the packages separate from the rest of your system, create a virtual environment before installing:

```bash
python -m venv .venv
source .venv/bin/activate # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook problems.ipynb
```

Optionally, [uv](https://docs.astral.sh/uv/) does the same thing faster:

```bash
uv venv
source .venv/bin/activate # Windows: .venv\Scripts\activate
uv pip install -r requirements.txt
jupyter notebook problems.ipynb
```

When the notebook opens, choose **Kernel → Restart Kernel and Run All Cells**. Each section ends with tests against FIPS 180-4, NIST's worked examples or `hashlib`, so if every cell runs without an `AssertionError`, the implementation is correct. The full run takes about 15 seconds, most of it the one-million-byte test in Problem 6.

## References

- NIST, [*FIPS 180-4: Secure Hash Standard*](https://doi.org/10.6028/NIST.FIPS.180-4)
- NIST, [*Examples with Intermediate Values: SHA-256*](https://csrc.nist.gov/CSRC/media/Projects/Cryptographic-Standards-and-Guidelines/documents/examples/SHA256.pdf)
- McLoughlin, Computational Theory module repository: <https://github.com/ianmcloughlin/computational-theory>

The notebook's final References section lists every source in full.

## AI Use

This project was developed with help from
[Claude Code](https://claude.com/claude-code) (Anthropic, model
Claude Opus 5.5) in VS Code. I used it as a learning and review aid,
in line with the module's AI guidance.

**Used for:**
- Reviewing markdown and code cells for accuracy, clarity and PEP 8
  compliance.
- Explaining concepts I was unsure of, such as NumPy `uint32` overflow
  behaviour and the Merkle–Damgård construction behind SHA-256.
- Helping debug errors, including the CRLF line-ending issue in
  `data/one-two-eight.txt` that changed the hash output.
- Drafting GitHub issue text and suggesting how to structure commits.
- Providing starting templates and draft wording (e.g. section
  outlines, the notebook introduction), which I adapted and rewrote.

**Not used for:** writing the core implementations. I wrote all the
functions myself, with small test snippets suggested by AI. AI
reviewed them and suggested fixes, which I evaluated and applied
by hand where appropriate.

All AI output was checked against FIPS 180-4, the NIST example
vectors and Python's `hashlib` before it went into the notebook.
Claude Code sessions don't have shareable links like claude.ai
chats, so none are included. Full conversation logs are available
on request.
