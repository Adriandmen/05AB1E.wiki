| Command | Elements Popped | Description |
|:-------:|:---------------:| ----------- |
| `Å!` | `a` | Produces a list of all factorials lower or equal than `a` |
| `Å0` | `a` | Produces a list of 0's with length **a** |
| `Å1` | `a` | Produces a list of 1's with length **a** |
| `Å2` | `a` | Produces a list of 2's with length **a** |
| `Å3` | `a` | Produces a list of 3's with length **a** |
| `Å4` | `a` | Produces a list of 4's with length **a** |
| `Å5` | `a` | Produces a list of 5's with length **a** |
| `Å6` | `a` | Produces a list of 6's with length **a** |
| `Å7` | `a` | Produces a list of 7's with length **a** |
| `Å8` | `a` | Produces a list of 8's with length **a** |
| `Å9` | `a` | Produces a list of 9's with length **a** |
| `Å?` | `a,b` | Check if **a** starts with **b** |
| `Å¿` | `a,b` | Check if **a** ends with **b** |
| `Å=` | `a` | Deck shuffle **a** (e.g. `[1, 2, 3, 4, 5, 6, 7] --> [1, 5, 2, 6, 3, 7, 4]`) |
| `Å≠` | `a` | Deck unshuffle **a** (e.g. `[1, 5, 2, 6, 3, 7, 4] --> [1, 2, 3, 4, 5, 6, 7]`) |
| `Åγ` | `a` | Run-length encode **a** |
| `ÅΓ` | `a,b` | Run-length decode **a** with **b** (pushes the elements and the chunk lengths separately) |
| `Å\` | `a` | Produces the main diagonal (left) of a matrix **a** |
| `Å/` | `a` | Produces the anti-diagonal (right) of a matrix **a** |
| `Å\|`| `a` | Produces the columns of a matrix **a** |
| `ÅΔ` | `a` | Computes the index of the first element of **a** for which `CODE` returns **1**. Usage: `ÅΔ CODE }` |
| `ÅA` | `a` | Computes the arithmetic mean of **a** |
| `ÅF` | `a` | Computes a list of all Fibonacci numbers lower or equal to **a** |
| `ÅG` | `a` | Computes a list of all Lucas numbers lower or equal to **a** |
| `ÅL` | `a,b` | Limit by, return **a** if **a** < **b** else **b** |
| `ÅM` | `a` | Previous prime. Highest prime less than **a** |
| `ÅN` | `a` | Next prime. Lowest prime greater than **a** |
| `Ån` | `a` | Nearest prime. In case of a tie, the higher prime is pushed |
| `ÅP` | `a` | Computes a list of all prime numbers lower or equal to **a** |
| `ÅT` | `a` | Computes a list of all triangular numbers lower or equal to **a** |
| `Å€` | `a,b` | Apply `CODE` to every **b**th element of **a**. Usage: `Åe CODE }`
| `ÅU` | `a,b` | Computes the **a**th **b**-gonal number |
| `Åf` | `a` | Computes the **a**th Fibonacci term |
| `Åg` | `a` | Computes the **a**th Lucas term |
| `Åp` | `a` | Produces a list of the first **a** primes |
| `Ål` | `a` | Produces the lower triangular matrix of **a** |
| `Åu` | `a` | Produces the upper triangular matrix of **a** |
| `Åœ` | `a` | Integer partitions of **a** (all possible combinations of positive integers that sum to **a**) |
| `Åβ` | `a,b` | Push **a** converted from custom base **b** |
| `Åв` | `a,b` | Push **a** converted to custom base **b** |
| `Å²` | `a` | Check whether **a** is a square number |
| `Å»` | `a` | Cumulative reduce left. Usage: `Å» CODE }` |
| `Å«` | `a` | Cumulative reduce right. Usage: `Å« CODE }` |
| `ÅÈ` | `a` | Produces a list of all non-negative even numbers lower or equal to **a** |
| `ÅÉ` | `a` | Produces a list of all non-negative odd numbers lower or equal to **a** |