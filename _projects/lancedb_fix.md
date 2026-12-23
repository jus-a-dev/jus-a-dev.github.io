---
layout: page
title: "LanceDB: three merged PRs"
description: "A filter-to-SQL fix and new is_null(), %, unary minus and abs() filters for LanceDB (12K stars)"
img: assets/img/8.jpg
importance: 1
category: open-source
github: https://github.com/lancedb/lancedb/pulls?q=is%3Apr+author%3Ajus-a-dev+is%3Amerged
---

Three merged pull requests to [LanceDB](https://github.com/lancedb/lancedb), the open-source vector database (12K stars), all to its expression filters: the `col(...)` objects you pass to `where()`, `count_rows()`, `update()` and `delete()`. The last two are part of the project's open "Expression API" issue ([#2951](https://github.com/lancedb/lancedb/issues/2951)).

## 1. Filters that lost their parentheses ([#6843](https://github.com/lancedb/lancedb/pull/6843), merged 22 Dec 2026)

- **The bug** ([#6842](https://github.com/lancedb/lancedb/issues/6842)). `update()`, `count_rows()` and `select()` turn expression filters into SQL text. DataFusion's unparser dropped the parentheses around `NOT`, `IN` and `IS [NOT] NULL` operands, so the SQL could match different rows from `where()`. In practice, `update()` could overwrite rows the filter did not select.
- **The fix.** The conversion in Rust now adds the missing parentheses before printing the SQL (+121/−1 lines, 3 files). A Python test checks that `where()`, `count_rows()` and `update()` pick the same rows, and a Rust test checks the generated SQL.

## 2. `is_null()` and `is_not_null()` ([#6860](https://github.com/lancedb/lancedb/pull/6860), merged 22 Dec 2026)

- **The gap** ([#6859](https://github.com/lancedb/lancedb/issues/6859)). There was no way to test for nulls. `col("s") == None` becomes `s = NULL`, which is never true in SQL, so it silently matched no rows.
- **The change.** `Expr.is_null()` and `Expr.is_not_null()`, wired from Python through the Rust binding to DataFusion (+156/−3 lines, 5 files). Tests cover `where()`, `count_rows()`, `update()`, `delete()`, `select()` and `merge_insert()`, check that NaN, empty lists and null struct fields are not treated as null, and check that remote tables send the same SQL. Grouped cases such as `(NOT flag) IS NULL` rely on the parentheses fix from #6843.

## 3. `%`, unary minus and `abs()` ([#6980](https://github.com/lancedb/lancedb/pull/6980), merged 23 Dec 2026)

- **The gap** ([#6978](https://github.com/lancedb/lancedb/issues/6978)). `col("id") % 2`, `-col("x")` and `abs(col("x"))` raised `TypeError`, although the same filters worked as SQL text.
- **The change.** All three on `Expr`, in Rust and Python (+195/−7 lines, 7 files), so filters like `(abs(col("change")) > 5) & (col("id") % 2 == 0)` work. `%` follows SQL rather than Python (`-7 % 3` is `-1`), which the docs now state; nulls stay null; integer `% 0` and negating a string or unsigned column raise errors, as they do in SQL text.

## Stack

`Rust` · `Python` · `DataFusion` · `SQL` · `pytest`
