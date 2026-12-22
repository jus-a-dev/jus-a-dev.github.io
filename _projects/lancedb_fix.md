---
layout: page
title: "LanceDB: filter-to-SQL fix"
description: "Merged fix to LanceDB (12K stars) so update() changes only the rows its filter selects"
img: assets/img/8.jpg
importance: 1
category: open-source
github: https://github.com/lancedb/lancedb/pull/6843
---

A merged contribution to [LanceDB](https://github.com/lancedb/lancedb), the open-source vector database (12K stars): [issue #6842](https://github.com/lancedb/lancedb/issues/6842) and [PR #6843](https://github.com/lancedb/lancedb/pull/6843), merged on 22 December 2026.

- **The bug.** `update()`, `count_rows()` and `select()` turn expression filters into SQL text. DataFusion's unparser dropped the parentheses around `NOT`, `IN` and `IS [NOT] NULL` operands, so the SQL could match different rows from `where()`. In practice, `update()` could overwrite rows the filter did not select.
- **The fix.** The conversion in Rust now adds the missing parentheses before printing the SQL (+121/−1 lines across 3 files).
- **The tests.** A Python test checks that `where()`, `count_rows()` and `update()` pick the same rows, and a Rust test checks the generated SQL.

## Stack

`Rust` · `Python` · `DataFusion` · `SQL`
