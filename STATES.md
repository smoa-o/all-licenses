# State File Rule

This file is used to **indicate the status** of this branch license files.

## Example & Explanation

See this example:
```yml
root:
  - name: MIT
    full-name: MIT License
    path: MIT
    state: verified
    note: The license of Massachusetts Institute of Technology.
    date: Dec. 19, 2026
    is-osi: true
  
  # ...other licenses
```

### Field `name`

This field is **required**.
It is used to identify the **name** of a license.

### Field `full-name`

This field is **optional**.
It is used to identify the **entire name** of a license.

### Field `path`

This field is **required** when `state` is **verified** or **partial**.
It is used to identify the **text file path** of this license in this branch.

### Field `state`

This field is **required**.
It is used to identify the **current status** of this license:

- **verified** -- The original text has been verified.
- **partial** -- Verified but only partial content.
- **pending** -- Found clues but haven't received the full text yet.
- **deprecated** -- Abandoned.
- **unverified** -- Doubtful yet to be investigated.

When state is **pending**, you should use the `clue` field
to identify the **clue file path** of this license.

*e.g.*
```yml
root:
  # ...

  - name: an-example-license
    state: pending
    clue: an-example-license.clue
    date: Dec. 19, 2026

  # ...
```

> note: There aren't any rules of `clue file`.
> It is only a text file.

### Field `note`

This field is **optional**.
It is used to identify the **note** of a license.

### Field `date`

This field is **required**.
It is used to identify the **last updated date** of this text.

### Field `is-osi`

This field is **optional**, default `false`.
Whether this license is approved by OSI (Open Source Initiative).
