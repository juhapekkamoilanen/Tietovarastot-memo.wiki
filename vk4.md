# Aggregation and cube

* ryhmittely ja koostekyselyt
  * `count, sum, min, max, avg`
  * `group by`, `having`
* also advanced / domain specific
* Red brick
  * `rank` "ranking/row number"
  * `ntile` "percentile"
  * `ratiototal` "ratio of total"
  * &rarr; `GROUP BY precentile`

## Roll-up

Sales of 4 types of cars:

| model | year | color | sales |
|-------|------|-------|-------|
| chevy | 1994 | black | 50    |
| chevy | 1994 | white | 40    |
| chevy | 1995 | white | 85    |
| chevy | 1995 | black | 115   |

Total 1994 model sales? Total 1995 model sales? Total 1994&1995 sales?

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
_**Note the un-symmetry:** 2 variables but only one `GROUP BY` (color)_

### Crosstabulation (pivoting)

| Chevy | 1994 | 1995 | ALL |
|-------|------|------|-----|
| black | 50   | 85   | 135 |
| white | 40   | 115  | 155 |
| ALL   | 90   | 200  | 290 |

_**Symmetric roll-up:** aggretions on both variables (dimensions)_  

> Hmm.. what about a third dimension?..

### Data cube

N-dimensions.  
_Example:_ third dimension - car model 

| Chevy | 1994 | 1995 | ALL |
|-------|------|------|-----|
| black | 50   | 85   | 135 |
| white | 40   | 115  | 155 |
| ALL   | 90   | 200  | 290 |

| Ford  | 1994 | 1995 | ALL |
|-------|------|------|-----|
| black | 50   | 85   | 135 |
| white | 40   | 115  | 155 |
| ALL   | 90   | 200  | 290 |

| Lada  | 1994 | 1995 | ALL |
|-------|------|------|-----|
| black | 50   | 85   | 135 |
| white | 40   | 115  | 155 |
| ALL   | 90   | 200  | 290 |