# Automated Shift Cipher Cryptanalysis Engine

A Java-based cryptanalysis tool designed to automatically break generalized substitution/shift ciphers without prior knowledge of the alphabet size ($N$) or shift key ($k$). It evaluates candidate plaintexts across variable character pools using English letter frequency analysis, n-gram matching, dictionary scoring, and structural heuristics.

## Key Features
- **Variable Alphabet Detection:** Iterates through prefix subsets ($N = 2 \dots 73$) of a base character pool (`a-z`, `A-Z`, `0-9`, and symbols) to determine the exact modulus used during encryption.
- **Multi-Metric Linguistic Scoring:** Ranks decrypted candidates using weighted scores from:
  - Common English dictionary word matches
  - Chi-squared / frequency distribution alignment (`ENGLISH_FREQ`)
  - Common English bigrams (`th`, `he`, `in`, etc.) and trigrams (`the`, `and`, `ing`, etc.)
  - Punctuation, capitalization structure, and round-trip encryption validation
- **Multi-Paragraph Support:** Automatically splits multi-paragraph ciphertext inputs and solves each block independently.
- **Iterative Implementations:** Includes three progressive versions (`ShiftCipherCryptanalysis`, `ShiftCipherCryptanalysis2`, and `ShiftCipherCryptanalysis3`) demonstrating algorithm optimization and scoring refinements.

## Project Structure
```text
CS2852/
├── ShiftCipherCryptanalysis.java    # Baseline brute-force solver with dictionary scoring
├── ShiftCipherCryptanalysis2.java   # Enhanced solver with frequency, n-gram, and round-trip scoring
└── ShiftCipherCryptanalysis3.java   # Refined scoring heuristics and precomputed lookup tables
