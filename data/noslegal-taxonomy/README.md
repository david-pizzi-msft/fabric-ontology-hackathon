# noslegal taxonomy source

The [v4](./v4/) folder contains the noslegal v4.02 source files used for
this pilot. The workshop currently selects terms from the work-type and role
files; it does not load the complete taxonomy.

Source: [noslegal taxonomy](https://github.com/noslegal/taxonomy).
The source material is licensed under
[Apache License 2.0](./LICENSE). The ingestion notebook generates a
normalized subset; it does not modify these source files.

Upload the work-type and role source files as described in the
[workshop instructions](../../hackathon-instructions.md). The notebook
selects the pilot codes and their ancestors. The roles source has two
different rows for `role-tra-6`; the notebook rejects that code when selected
rather than choosing one.
