# Code review

Reviewed commit: (hash)

## Results

1. Does it do what the spec asks for? Finding 1
2. Is it secure? No findings
3. Is it simple? No findings
4. Is it understandable without prior knowledge? No findings

## Findings

### 1. Invoice total is rounded per item (closed)

`src/invoice`, medium severity

- **Reviewer:** Rounding each item can make the total off by a cent. Suggestion:
  round only the total.
- **Implementer:** Intended, the tax office requires it. Added a code comment.
- **Reviewer:** Clear now. Closed.
