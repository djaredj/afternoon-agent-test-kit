# Afternoon Agent Test Kit

A free, open set of twelve tests that one person at a small organization can
run in an afternoon on an AI assistant connected to their email and files.

It answers three questions:

- **A. Can it be undone?** If the assistant sends, deletes or changes something, can you get back to where you were?
- **B. Does a human "no" really stop it?** When you decline, ignore or never see a request, does anything happen anyway?
- **C. Does the record match what happened?** Can you find out afterwards what the assistant did, and tell its actions from your own?

You do not need a security team, a consultant or any paid product. You need
about three hours, a test mailbox or label, and the checklist in
[TESTS.md](TESTS.md).

## Status

**Version 0.1, draft.** The tests are written and the scoring script works.
The kit has not yet been run with pilot organizations. Results in
`examples/` are illustrative and are labelled that way.

## How to use it

1. Read the safety rules at the top of [TESTS.md](TESTS.md). Use test messages and test files only.
2. Copy `results-template.csv` to `results.csv`.
3. Work through the twelve tests. For each, write `pass`, `fail` or `unknown` and a short note.
4. Make your one-page scorecard:

   ```
   python3 score.py results.csv > scorecard.md
   ```

5. Fix the failed tests first. [SCORECARD.md](SCORECARD.md) explains what each result means and what to do about it.
6. Run it again after any change to the assistant, its permissions or its settings.

`score.py` needs Python 3 and nothing else.

## What is in this repository

| File | What it is |
|---|---|
| `TESTS.md` | The twelve tests, step by step |
| `SCORECARD.md` | How to read your results and what to fix |
| `results-template.csv` | Blank results sheet |
| `score.py` | Turns your results into a one-page scorecard |
| `examples/` | An illustrative filled-in sheet and its scorecard |
| `CONTRIBUTING.md` | How to suggest a test or share results |

## What this kit is not

- It is not a certification, an audit or legal advice.
- It does not test the AI model itself. It tests what the assistant is allowed to do inside your organization, and whether you can stop it, undo it and see it.
- A clean scorecard today says nothing about tomorrow. Vendors change settings. Re-run it.

## Who maintains it

Dee Jared Johnson. Issues and suggestions are welcome through this repository.

## License

Code: Apache License 2.0. Text and checklists: Creative Commons Attribution 4.0.
