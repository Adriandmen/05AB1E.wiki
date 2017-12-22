Note that if an element is parenthesised (e.g. `(a,)`), then it is optional and needs not to exist on the stack in order for the command to execute. It might have different uses depending on whether the argument is present or not, but that is clarified for each command which acts like this.

## Commands

Command|Elements Popped|Description|
:-----:|:-------------:|-----------|
`ǝ` | `a,b,c` | Insert **b** into **a** on location **c**
`ʒ` | `a` | Filter **a**. Keep the elements where the result of the code is `1`: usage `ʒCODE}`
`α` | `a,b` | Push the absolute difference of **a** and **b**
`β` | `a,b` | Push **a** converted from base **b** (arbitrary)
`γ` | `a` | Push **a** split into chunks of consecutive equal elements
`δ` | `a,b` | Outer Product. Get the next command, and push it double-vectorized
`ε` | `a` | Map. Apply each on **a**: usage `εCODE}`
`Δ` | `a` | Fixed-point. Repeat `CODE` until **a** doesn't change: usage `ΔCODE}`
`ζ` | `a,(b)` | Push zipped **a** with filler **b** (standardized to space)
`η` | `a` | Push the prefixes of **a**
`и` | `a,b` | Repeat list **a** **b** times (n-repeat)
`θ` | `a` | Last element. Push `a[-1]`
`в` | `a,b` | Push **a** converted to base **b** (arbitrary)
`м` | `a,b` | Push **a** with elements that also occur in **b** removed
`н` | `a` | First element. Push `a[0]`
`Θ` | `a` | Push 05AB1E truthified **a** (a == 1)
`Σ` | `a` | Sort **a** by the result of `CODE`. Usage: `ΣCODE}`
`Ω` | `a` | Random choice. Push a random element of **a**
`≠` | `a` | Push 05AB1E falsified **a** (a != 1)
`∊` | `a` | Push vertically mirrored **a**
`∍` | `a,b` | Push **a** extended/shortened to length **b**
`∞` | `a` | Push mirrored **a**
`!` | `a,` | Push the factorial of **a**
`#` | `a` | Break if the top of the stack is truthy (used in infinite loops)
`#` | `a` | If **a** contains spaces, split by spaces.
`%` | `a,b` | Modulo. Push `(a % b)`
`&` | `a,b` | Bitwise AND. push **a** AND **b**
`(` | `a` | Negative. Push **-a**
`*` | `a,b` | Multiplication. Push `(a * b)`
`+` | `a,b` | Addition. Push `(a + b)`
`,` | `a` | Print **a**
`-` | `a,b` | Subtraction. Push `(a - b)`
`/` | `a,b` | Division. Push `(a / b)`
`:` | `a,b,c` | `a.replace(b, c)` / infinite replacement
`;` | `a` | Halve. Push `a / 2`
`<` | `a` | Decrement. Push `a - 1`
`>` | `a` | Increment. Push `a + 1`
`?` | `a` | Print **a**, with no newline
`@` | `a` | Pop and push the element at index **a** in the stack (0-indexed)
`B` | `a,b` | Base Conversion. push `base(a, b)`
`C` | `a` | Convert from binary to integer. Push `int(a, 2)`
`D` | `a` | Duplicate. Push `a, a`
`F` | `a` | `for N in range(0, a) { }: F(commands)} / N = variable`
`G` | `a` | `for N in range(1, a) { }: F(commands)} / N = variable`
`H` | `a` | Convert from hexadecimal to integer. Push `int(a, 16)`
`J` | `a` | Join. Push `''.join(a)` if **a** is list; Else, push `''.join(stack)`
`K` | `a,b` | Push **a** without **b**'s
`L` | `a` | Inclusive range. Push `[1 .. a]`
`O` | `a` | Push total sum of **a** if **a** is list, else total sum of stack
`P` | `a` | Push total product of **a** if **a** is list, else total product of stack
`Q` | `a,b` | Equals? Push `a == b` (bool)
`R` | `a` | Push **a** reversed
`S` | `a` | Push all chars **a** separately onto the stack
`U` | `a` | Assign **X** to **a**
`V` | `a` | Assign **Y** to **a**
`^` | `a,b` | Push `a XOR b`
`_` | `a` | Push negative bool
<code>`</code> | `a` | Push all the items of **a** into the stack
`a` | `a` | Push `is_alpha(a)`
`b` | `a` | Push **a** in binary
`c` | `a,b` | Number of combinations; push `a nCr b`
`d` | `a` | Push `is_number(a)`
`e` | `a,b` | Number of permutations; push `a nPr b`
`f` | `a` | Push list of prime factors of **a** without counting multiplicities
`g` | `a` | Push the length of **a**
`h` | `a` | Convert from integer to hexadecimal. Push `hex(a)`
`i` | `a` | If statement. Usage: `iTHEN}: if true { then }`
`j` | `a,b` | Same as `J`, with each substring right justified with a minimum length of **b**
`k` | `a,b` | Push the index of **b** in **a** (0 indexed, -1 when not found)
`l` | `a` | Lowercase. Push `lower_case(a)`
`m` | `a,b` | Exponentiation. Push `a ** b`
`n` | `a` | Square. Push `a ** 2`
`o` | `a` | Push `2 ** a`
`p` | `a` | Primality checking. Push `isPrime(a)`
`s` | `a,b` | Swap. Push `b, a`
`t` | `a` | Square root. Push `sqrt(a)`
`u` | `a` | Uppercase. Push `upper_case(a)`;
`v` | `a` | Range loop - `for y in a` (y = string, N = index)
`x` | `a` | Push `a, 2a`
`z` | `a` | Inverse. Push `1 / a`
`}` | - | Close a single if statement, loop, etc.
`]` | - | Close all loops and if statements
`{` | `a` | Sort. Push `sorted a`
`~` | `a,b` | Logical OR. Push `a OR b`
`Λ` | `a,b,c` | Store **a** canvas with `{a: num, b: filler, c: pattern}` (todo: docs)
`‚` | `a,b` | Pair. Push `[a, b]`
`ƒ` | `a` | Push `for N in range(0, a + 1)`
`†` | `a,b` | Push **a** with **b** filtered to the front
`‡` | `a,b,c` | Transliterate. Push `a.transliterate(b -> c)`
`ˆ` | `a` | Add to global array
`‰` | `a,b` | Divmod. Push `a divmod b`
`Š` | `a,b,c` | Triple swap. Push `c, a, b`
`‹` | `a,b` | Less than. Push `a < b`
`Œ` | `a` | Substrings. Push `substrings(a)`
`Ć` | `a` | Push enclosed **a**: `a + a[0]`
`ƶ` | `a` | Push lifted **a**, each element is multiplied by its index (1-indexed)
`Ā` | `a` | Push truthified **a**
`–` | `a` | `if 1, print N` (used in loops)
`—` | `a` | `if 1, print y` (used in loops)
`˜` | `a` | Push deep flattened **a**
`™` | `a` | Title capitalisation. Push `title_cased(a)`
`š` | `a` | Swap capitalisation. Push `switch_cased(a)`
`›` | `a,b` | Greater than. push `a > b`
`œ` | `a` | Permutations. Push `permutations(a)`
`ć` | `a` | Push head_extracted **a**: `a[1:], a[0]`
`Ÿ` | `(a,)b` | Inclusive binary range; push [a, ..., b] if **b** is not a list, else push [b[0],...,b[1],...,b[n]]
`¡` | `a,b` | Split **a** on **b**. Push `a.split(b)` 
`¢` | `a,b` | Count the occurrences of **b** in **a**. Push `a.count(b)`
`£` | `a,b` | Head. Push `a[0:b]`
`¥` | `a` | Push the deltas of **a**
`¦` | `a` | Tail (remove the first element). Push `a[1:]`
`§` | `a` | Cast to string. Push `str(a)`
`¨` | `a` | Pop (remove the last element). Push `a[0:-1]`
`ª` | `a` | Sentence capitalisation. Push `sentence_cased(a)`
`«` | `a,b` | Merge/Concatenate. Push `merged(a,b)` if both are lists, else push `concatenated(a, b)`
`°` | `a` | Push `10**a`
`±` | `a` | Bitwise not (complement). Push `~a`
`µ` | `a` | `while counter_variable != a, do...` (used to find the **n**th number which satisfies a condition)
`·` | `a` | Double. Push `2 * a`
`¸` | `a` | Wrap / Listify. Push `[a]`
`»` | `(a)` | if `(a)` is a list, join it by newlines, else join stack by newlines
`½` | `a,` | if 1, then increment the `counter_variable`
`¿` | `(a,)b` | Greatest common divisor. Push `gcd(b)` if **b** is list, else push `gcd([b, a])`
`À` | `a` | Push **a** rotated 1 left
`Á` | `a` | Push **a** rotated 1 right
`Â` | `a` | Push bifurcated  **a**
`Ã` | `a,b` | Push `a.keep(b)`
`Ä` | `a` | Absolute value. Push `abs(a)`
`Æ` | `a` | Push reduced substraction **a**
`Ç` | `a` | ord. Push ASCII value of **a**
`È` | `a` | Even? Push `a % 2 == 0`
`É` | `a` | Odd? Push `a % 2 == 1`
`Ê` | `a,b` | Not equals? Push `a != b`
`Ë` | `a` | Push 1 if all elements are equal, 0 otherwise
`Ì` | `a` | Push `a + 2`
`Í` | `a` | Push `a - 2`
`Ï` | `a,b` | Push the elements from **a** at which the same index at **b** is 1
`Ñ` | `a` | Divisors. Push `divisors(a)`
`Ò` | `a` | Push the list of prime factors of **a**, counting multiplicities.
`Ó` | `a` | Push the list of exponents of the prime factorisation (`2^a`, `3^b`, `5^c`, `7^d`, etc.)
`Ô` | `a` | Push connected uniquified **a**
`Õ` | `a` | Totient. Push `euler_totient(a)`
`Ö` | `a,b` | Divisible? Push `a % b == 0`
`×` | `a,b` | Push `a × b` (strings)
`Ø` | `a` | Push **a**th prime (zero-indexed)
`Ù` | `a` | Deduplicate. Push uniquified **a**
`Ú` | `a` | Push reverse uniquified **a**
`Û` | `a,b` | Left strip. Push **a** with leading **b**'s trimmed off
`Ü` | `a,b` | Right strip. Push **a** with trailing **b**'s trimmed off
`Ý` | `a` | Inclusive 0-based range. Push `[0 .. a]`
`Þ` | `a` | Push stringified `float(a)`
`ß` | `a` | Minimum. Extract smallest element of list
`à` | `a` | Maximum. Extract greatest element of list
`á` | `a` | Push the letters of **a**
`â` | `a,b` | Push the cartesian product of **a** and **b**
`ã` | `(a,)b` | Push cartesian product of `b.repeat(2)` if **b** is list, else cartesian product of `a.repeat(b)`
`ä` | `a,b` | Push **a** sliced into **b** pieces
`å` | `a,b` | Check if **b** occurs in **a**. Push `b in a`
`æ` | `a` | Powerset. Push `powerset(a)`
`ç` | `a` | Push char **a**
`è` | `a,b` | Indexing. Push `a[b]`
`é` | `a` | Push sorted **a** by length
`ê` | `a` | Push `sorted_uniquified(a)`
`ì` | `a,b` | Push `a.prepend(b)`
`í` | `a` | Reverse each. Push `[reversed Q for Q in a]` (short for `€R`)
`î` | `a` | Ceil. Push `round_up(a)`
`ï` | `a` | Trim decimals. Push `int(a)`
`ñ` | `a,b,c` | Push `a + b` merged with **c** as merge character
`ò` | `a` | Round. Push `round_nearest(a)` (bankers rounding)
`ó` | `a` | Floor. Push `round_down(a)`
`ô` | `a,b` | Push **a** split in pieces of **b**
`ö` | `a,b` | Convert **a** from base **b** to integer. Push `int(a, b)`
`÷` | `a,b` | Integer division. Push `a // b`
`ø` | `(a,)b` | Push `zip(b)` if **b** is list, else `zip(a,b)`
`ù` | `a,b` | Push **a** with elements of length **b**
`ú` | `a,b` | Push **a** padded with **b** spaces in the front
`û` | `a` | Push `palindromized(a)`, `12345` becomes `123454321` (`a + a[::-1][1:]`)
`ý` | `(a),b` | Push `b.join(a)` if **a** is a list, else `b.join(stack)`
`þ` | `a` | Push the digits of **a**
`.å`| `a,b` | Push `a in b` (vectorized)
`.A`| `a` | Push acronymified **a**
`.b`| `a` | Push `letterified(a)`
`.B`| `a` | Push `squarified(a)`
`.c`| `a` | Push `centralized(a)` focused to the left
`.C`| `a` | Push `centralized(a)` focused to the right
`.D`| `a,b` | Push **b** copies of **a**
`.e`| `a` | Run with experimental python evaluation (does not work in safe mode)
`.E`| `a` | Run with experimental batch evaluation (does not work in safe mode)
`.h`| `a,b` | Bijective base. Bijectively convert **a** from base 10 to base **b**
`.H`| `a,b` | Bijectively convert **a** from base **b** to base 10
`.j`| `a` | 0-indexed `max_spaces.join(stack) grid` (deprecated)
`.J`| `a` | 1-indexed `max_spaces.join(stack) grid` (deprecated)
`.l`| `a` | Is lowercase? Push `is_lower(a)`
`.L`| `a,b` | Levenshtein distance. Push `levenshtein(a, b)`
`.M`| `a` | Mode. Push most frequent element in **a**
`.m`| `a` | Counter-Mode. Push least frequent element in **a**
`.n`| `a,b` | Logarithm. Push `log_b(a)`
`.N`| `a` | Push `hashed(a)`
`.o`| `a,b` | Push `overlap(b)` (deprecated)
`.O`| `a,b` | Push `connected_overlap(b)` (deprecated)
`.p`| `a` | Prefixes. Push `prefixes(a)`
`.R`| `a` | Random element. Push `random_pick(a)`
`.r`| `a` | Shuffle. Push `random_shuffle(a)`
`.s`| `a` | Suffixes. Push `suffixes(a)`
`.S`| `a,b` | Push 1 if `a > b`, -1 if `a < b`, 0 if `a == b` 
`.u`| `a` | Is uppercase? Push `is_upper(a)`
`.V`| `a` | Run as 05AB1E code
`.w`| `a` | Push `a.readall()` (internet access, doesn't work in safe mode) (returns 0 on error)
`.W`| `a` | Wait **a** milliseconds
`.x`| `a,b` | Push the element in **a** closest to **b**
`.:`| `a,b,c` | Replace all. Push `a.replace(b, c)`
`.;`| `a,b,c` | Replace first. Push `a.replace_first(b, c)`
`.²`| `a` | Logarithm with base 2; Push `log_2(a)`
`.ï`| `a` | Check if a is an integer. Push `is_int(a)`
`.¿`| `(a,)b` | Least common multiple (lcm / hcf). Push `lcm(b)` if **b** is list, else push `lcm(b, a)`
`.ˆ`| `a` | Insert **a** into global array and after quit, print `array[input_1]`
`.^`| `a` | Insert **a** into global array with immediate sorting and after quit, print `array[input_1]`
`.ø`| `a,b` | Surround **a** with **b**
`.×`| `a,b` | Push the list **a** repeated **b** times
`.∞`| `a` | Push intersected mirror **a**
`.¥`| `a` | Push undelta **a**
`.ǝ`| `a` | Print **a** to STDERR
`.∊`| `a` | Push intersected vertical mirror **a**
`.Λ`| `a,b,c` | Store **a** canvas with `{a: num, b: filler, c: pattern}` and push the string to the stack
`.Ø` | `a` | Push 0-indexed number of the greatest prime less than or equal to **a**
`.ò` | `a,b` | Round **a** with **b** digits precision (bankers rounding)
`т`  | - | Push 100
`₁`  | - | Push 256
`₂`  | - | Push 26
`₃`  | - | Push 95
`₄`  | - | Push 1000
`₆`  | - | 
`"`  | - | start/end string literal
`$`  | - | Push 1 and input (used for sequences)
`'`  | - | Push a character literal ( 'a pushes "a" )
`)`  | - | Wrap total stack to an array
`.`  | - | Two char functions
`0`  | - | Numeric literal
`1`  | - | Numeric literal
`2`  | - | Numeric literal
`3`  | - | Numeric literal
`4`  | - | Numeric literal
`5`  | - | Numeric literal
`6`  | - | Numeric literal
`7`  | - | Numeric literal
`8`  | - | Numeric literal
`9`  | - | Numeric literal
`=`  | - | Print last item
`A`  | - | Lowercase alphabet. Push 'abcdefghijklmnopqrstuvwxyz'
`E`  | - | Push the evaluated input.
`I`  | - | Push the input.
`M`  | - | Push the largest number in the stack
`N`  | - | Reserved for variables
`T`  | - | Push 10
`W`  | - | Push min(a) without popping
`X`  | - | Integer variable
`Y`  | - | Integer variable
`Z`  | - | Push max(a) without popping
`[`  | - | Start an infinite loop
`\`  | - | Delete last item
`]`  | - | End infinite loop
`q`  | - | Terminates the program
`r`  | - | Reverse stack
`w`  | - | Wait one second
`y`  | - | Push string variable (used in mapping loops)
`\|`  | - | Push the rest of input as an array with strings
`}`  | - | Used to close if statements, loops, etc.
`Ƶ`  | - | Convert the next char from base 255 to base 10 and add 101
`€`  | - | Single-function map. Apply the next command to each element in the list.
`„`  | - | 2-char string / can also be used for 2 compressed strings
`…`  | - | 3-char string / can also be used for 3 compressed strings
`Ž`  | - | Break if the stack is empty
`‘`  | - | For compressed strings (upper)
`’`  | - | For compressed strings (no implicit space)
`“`  | - | For compressed strings (normal)
`”`  | - | For compressed strings (title)
`•`  | - | Start/End a 1-9 char compressed string
`ā`  | - | Length range (Get **a**). Push `range(1, len(a) + 1)`
`¤`  | - | Get **a**. Push `tail(a)`
`©`  | - | Store **a** in register_c without popping
`¬`  | - | Get **a**. Push `head(a)`
`®`  | - | Push the last item from register_c
`¯`  | - | Push global array
`²`  | - | Push the second item from the input history
`³`  | - | Push the third item from the input history
`´`  | - | Clear global array
`¶`  | - | Push newline character
`¹`  | - | Push the first item from the input history
`º`  | - | Is the stack non-empty? Push `len(stack) > 0`
`¼`  | - | Increment counter variable. counter_variable += 1
`¾`  | - | Push counter_variable
`Å`  | - | List commands
`Î`  | - | Push 0 and input
`Ð`  | - | Triplicate top of stack (pop **a**, push **a**, push **a**, push **a**)
`ë`  | - | Else statement
`ð`  | - | Push a space character
`õ`  | - | Push empty string
`ü`  | - | Pairwise command (vectorizes if the first element is a list)
`ÿ`  | - | Used for string interpolation, pop **a** and replace `ÿ` with `str(a)`
`.€` | - | Debug printer
`.ä` | - | Debug printer
`.0` | - | Throw a division by zero error
`.g` | - | Push length of stack
`.«` | - | Foldr. Folds a dyadic command between each element in a list from right to left
`.»` | - | Foldl. Folds a dyadic command between each element in a list from right to left with opposite right/left operands
`.À` | - | Rotate stack 1 left
`.Á` | - | Rotate stack 1 right
`.•` | - | Decompress a base 255 alphabet based string

## `ž` - Commands

Command|Description|
-------|-----------|
`ža` | Push current hours
`žb` | Push current minutes
`žc` | Push current seconds
`žd` | Push current microseconds
`že` | Push current day
`žf` | Push current month
`žg` | Push current year
`žh` | Push `[0-9]`
`ži` | Push `[a-zA-Z]`
`žj` | Push `[a-zA-Z0-9_]`
`žk` | Push `[z-aZ-A]`
`žl` | Push `[z-aZ-A9-0_]`
`žm` | Push `[9-0]`
`žn` | Push `[A-Za-z]`
`žo` | Push `[Z-Az-a]`
`žp` | Push `[Z-A]`
`žq` | Push `pi`
`žr` | Push `e`
`žs` | Pop **a**, push `pi` to **a** digits (max. 100000)
`žt` | Pop **a**, push `e` to **a** digits (max. 10000)
`žu` | Push `()<>[]{}`
`žv` | Push `16`
`žw` | Push `32`
`žx` | Push `64`
`žy` | Push `128`
`žz` | Push `256`
`žA` | Push `512`
`žB` | Push `1024`
`žC` | Push `2048`
`žD` | Push `4096`
`žE` | Push `8192`
`žF` | Push `16384`
`žG` | Push `32768`
`žH` | Push `65536`
`žI` | Push `2147483648`
`žJ` | Push `4294967296`
`žK` | Push `[a-zA-Z0-9]`
`žL` | Push `[z-aZ-A9-0]`
`žM` | Push `"aeiou"`
`žN` | Push `"bcdfghjklmnpqrstvwxyz"`
`žO` | Vowels including y. Push `"aeiouy"`
`žP` | Push `"bcdfghjklmnpqrstvwxz"`
`žQ` | Push printable ASCII character set (32-128)
`žR` | Push `"ABC"`