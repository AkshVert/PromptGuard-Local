PromptGuard Local

A dependency-free Python CLI that redacts common credential patterns and email addresses before sharing logs or prompts with AI tools. All processing is local; no network requests or model required.
Quick start

Requires Python 3.10+. From the extracted project directory:
python -m promptguard sample.txt
python -m promptguard sample.txt --output clean.txt
python -m promptguard sample.txt --check
python -m unittest discover -s tests -v
Optional installation: python -m pip install 

Features
- Recognizes GitHub token patterns, bearer credentials, PEM private key blocks and email addresses.
- Replaces matches with typed placeholders and reports counts to stderr, never matched values.
- Accepts UTF-8 files or stdin (-); refuses to overwrite existing output files.
- Check mode emits counts only: exit 0 for no matches, 1 for matches, 2 for errors.
- Automated unit and CLI integration tests; GitHub Actions Python version matrix.
  
Example: Contact demo@example.com becomes Contact [REDACTED_EMAIL].

Design and limitations
The regex engine applies rules sequentially, with private keys and GitHub tokens first. The tool reads the entire input into memory. Pattern matching is not comprehensive DLP: it can miss secrets, names, phone numbers, encoded credentials and unfamiliar formats, or redact harmless text. Review output manually before sharing. Never treat a clean check as proof that data is safe. This is not a prompt injection detector.

This project demonstrates regex, CLI design, privacy-aware processing, packaging and testing.
