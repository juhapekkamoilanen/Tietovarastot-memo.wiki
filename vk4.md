# Aggregation and cube

* ryhmittely ja koostekyselyt
  * `count, sum, min, max, avg`
  * `group by´, `having`
* also advanced / domain specific
* Red brick
  * `rank` "ranking/row number"
  * `ntile` "percentile"
  * `ratiototal` "ratio of total"
  * &rarr; `group by precentile`

## Karkeistus relaatiossa

Sales of 4 types of cars:

| model | year | color | sales |
|-------|------|-------|-------|
| chevy | 1994 | black | 50    |
| chevy | 1994 | white | 40    |
| chevy | 1995 | white | 85    |
| chevy | 1995 | black | 115   |

Total 1994 model sales? Total all sales?

| model | year | color | sales |
|-------|------|-------|-------|
| chevy | 1994 | black | 50    |
| chevy | 1994 | white | 40    |
| chevy | 1995 | ALL   | 90    |
| chevy | 1995 | black | 115   |
| chevy | 1995 | white | 85    |
| chevy | 1995 | ALL   | 200   |
| chevy | ALL  | ALL   | 290   |

ALL = `null`

