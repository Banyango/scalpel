---
file: path/to/target/file
type: add | modify | move | delete
impact: low | medium | high
step: 1  # position in the review reading order across all plans
---

## Why

One sentence: what this change achieves.

## Risks

<!-- Omit this section entirely when impact is low and nothing below applies. -->
- **Breaks:** callers, contracts, or behavior that change for existing users of this file. Name them.
- **Depends on:** other plans that must land first or together.
- **Watch:** the one or two things most likely to go wrong (data loss, ordering, concurrency, migration, security).

## Steps

1. [L12] Rename `old_name` → `new_name`.
2. [L40-58] **Core change** — rewrite `parse()` to stream instead of buffer:

   ```language
   def parse(stream):
       for chunk in stream:   # was: data = stream.read()
           ...
   ```

3. [L90] Update the docstring for `parse()`.

## Done When

- [ ] One observable behavior per line that proves the change works.
