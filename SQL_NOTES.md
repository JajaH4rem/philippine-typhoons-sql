# SQL notes

Things I got wrong while writing the queries in `QUESTIONS.md`.

## Wrong comparison operator

`>=` instead of `=` gave me 247 rows when the answer was 25. Same thing on
"wind over 120", where `>= 120` added 8 storms that were exactly 120.

Neither query failed. The counts just looked believable.

## COUNT and AVG treat empty values differently

`COUNT(*)` counts rows. `COUNT(column)` counts only the rows that have a value.
969 and 695 here.

`AVG()` skips the empty ones too, which is what made the Mindanao average wrong.

## WHERE and HAVING

`WHERE` filters rows before grouping. `HAVING` filters groups after, so it
cannot see a normal column.

Putting `wind_kts IS NULL` in `HAVING` quietly gave me 2 decades out of 5.

## Dividing whole numbers

`70 / 233` is 0, not 0.30. Two whole numbers give a whole number.

`100.0 * 70 / 233` fixes it, but the `.0` has to come before the division, not
after.

## AND before OR

`AND` is read before `OR`. Mixing them without brackets changed my count from 6
to 74.

## SQLite is more relaxed than Postgres

Two things that work in SQLite but not Postgres: double quotes around text, and
selecting a column that is not in the `GROUP BY`.

The second one surprised me because SQLite returned the right names anyway.
