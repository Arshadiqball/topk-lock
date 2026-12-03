# topk-lock

People setting how many passages a retriever returns.

The count is the number in the retrieval spec.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/topk-lock
```

Manual:

```bash
cp -r skills/topk-lock ~/.claude/skills/topk-lock
```

## Command

```bash
python skills/topk-lock/scripts/check.py check skills/topk-lock/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
