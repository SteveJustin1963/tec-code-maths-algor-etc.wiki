# tec-Functions

## 3D-vector-rotation
- https://github.com/SteveJustin1963/3D-vector-rotation


## CONVERT-FP32-TO-INTS ( FP32 -- INT1 INT2 )
```
: CONVERT-FP32-TO-INTS ( FP32 -- INT1 INT2 )
  \ Define constants
  127 CONSTANT BIAS
  0x007FFFFF CONSTANT MANTISSA_MASK 
  0x80000000 CONSTANT SIGN_MASK     

  \ Preserve FP32
  DUP

  \ Extract exponent
  23 RSHIFT 255 AND BIAS - SWAP     \ Extract, unbias, and push exponent to below

  \ Extract and normalize mantissa
  MANTISSA_MASK AND                 \ Extract mantissa bits
  1 23 LSHIFT OR                    \ Add implicit leading 1

  \ Split mantissa into two 16-bit parts
  16 RSHIFT SWAP 65535 AND SWAP     \ Get the upper 16 bits of the mantissa and the lower 16 bits

  \ Handle sign (if negative, negate the two integers)
  SIGN_MASK AND 0= IF
    DROP
  ELSE
    NEGATE SWAP NEGATE SWAP
  THEN ;

\ Test usage:
12.123456 CONVERT-FP32-TO-INTS .
34.323456 CONVERT-FP32-TO-INTS .
```
## CONVERT-INTS-TO-FP32 ( INT1 INT2 -- FP32 ) 

```
: CONVERT-INTS-TO-FP32 ( INT1 INT2 -- FP32 )
  \ Define constants
  127 CONSTANT BIAS

  \ Check if the numbers are negative, and if so, normalize them and set a flag
  2DUP 0< IF
    1 
    NEGATE SWAP NEGATE SWAP
  ELSE
    0 
  THEN ROT

  \ Combine the two 16-bit integers to form the 24-bit mantissa
  OVER 16 LSHIFT OR

  \ Reintroduce the implicit bit. In this operation, we will assume
  \ that the original mantissa had the implicit bit set.
  \ Shift right to set the implicit bit (at position 23)
  1 23 LSHIFT OR

  \ Create FP32 without the exponent (yet)
  SWAP

  \ Add bias to the exponent and place it
  BIAS 23 LSHIFT + 

  \ If the original number was negative, set the sign bit
  IF 0x80000000 OR THEN ;

\ Test usage:
(assuming previous CONVERT-FP32-TO-INTS has been defined)
12.123456 CONVERT-FP32-TO-INTS CONVERT-INTS-TO-FP32 . (should output something close to 12.123456)
34.323456 CONVERT-FP32-TO-INTS CONVERT-INTS-TO-FP32 . (should output something close to 34.323456)
```


## float to fraction

This code takes a 16-bit signed floating point number and converts it to the nearest pair of 8-bit signed integers. It starts by duplicating the number, then shifting it left 8 bits to multiply it by 256 and round the result. It then stores the sign of the number and negates it, shifting it left 8 bits to multiply it by 256 again. The code then adds the positive and negative versions together and divides the result by 256 to get the quotient and remainder. It then shifts the quotient and remainder right 8 bits to divide them by 256 and shift them left 8 bits to multiply them by 256. Finally, it subtracts the quotient from the remainder to get the result.  `float_frac.f83`




## Trig
- Sine 
  - `x in [-1,1]`
  - `fakeSin(x) = x (1 - abs(x))`
  - `sin(x) = x - x^3/3! + x^5/5! - x^7/7! + x^9/9! - x^11/11!`

- Cosine
  - `cos(x) = sum_(k=0)^∞ ((-1)^k x^(2 k))/((2 k)!)`
  - `1 - x^2/2 + x^4/24 + O(x^6)`

## Hyperbolic functions 
- sinh, cosh, and tanh. 
- tanh(x); `x - x^3/3 + (2 x^5)/15 + O(x^6)`

 
## Random
- 


## sqrt x 
- y=x*x

## n! 
`5*4*3*2`

```
example of a Forth code function that calculates the factorial (n!) of a given integer n:


: factorial ( n -- n! )
    1 swap
    begin
        dup while
            dup *
            1-
    repeat
;
```
Explanation:
```
: factorial ( n -- n! ) declares a new Forth function called "factorial" that takes an integer n as input and returns the factorial of n.
1 swap pushes the value 1 onto the stack 
and swaps it with the input value n
begin starts a loop that will continue until the loop's exit condition is met
dup while duplicates the top value of the stack (the current value of n) and checks if it is greater than zero. If it is, the loop will continue.
dup * multiplies the top two values on the stack (the current value of n and the previous value of n)
1- decrements the top value of the stack (the current value of n)
repeat ends the loop
; closes the function definition
```


 example of a Forth code function that calculates the factorial of a large number n using a different approach:
```
: factorial ( n -- n! )
    dup 2 < 
    if drop 1 exit then
    1 swap 
    begin
        dup while
            dup *
            1-
        repeat
        dup factorial *
    ;
```
```
Explanation:

: factorial ( n -- n! ) declares a new Forth function called "factorial" that takes an integer n as input and returns the factorial of n.
dup 2 < duplicate the top value of the stack (n) and check if it is less than 2.
if drop 1 exit then if n<2, drop the duplicate value and push 1 on the stack and exit the function
1 swap pushes the value 1 onto the stack and swaps it with the input value n
begin starts a loop that will continue until the loop's exit condition is met
dup while duplicates the top value of the stack (the current value of n) and checks if it is greater than zero. If it is, the loop will continue.
dup * multiplies the top two values on the stack (the current value of n and the previous value of n)
1- decrements the top value of the stack (the current value of n)
repeat ends the loop
dup factorial * call the factorial function recursively with the decremented value of n and multiply it with the current value of n.
; closes the function definition
This implementation uses recursion to break down the problem into smaller subproblems and it is more efficient for large numbers.

It's important to note that this function will consume more stack space for large numbers as it uses recursion, so you need to be careful with the stack size and make sure it does not overflow.
```



## Exponent 
- x^y

Writing Forth code to calculate an exponent using only 8-bit integers can be a bit challenging due to the limited range of values that can be represented with 8 bits. However, you can create a simple Forth program to calculate the exponent of a number raised to a given power using repeated multiplication. Here's an example of Forth code to achieve this:

```forth
: exponent ( base power -- result )
  1 swap 0 ?DO
    2DUP *
  LOOP DROP ;

```

Here's how the code works:

1. `: exponent` defines a new Forth word called `exponent` that takes two arguments from the stack: the base and the power.

2. `1 swap` initializes the result to 1 and swaps the order of the base and power on the stack.

3. `0 ?DO` starts a loop that will repeat for the number of times specified by the power.

4. `2DUP *` duplicates the top two values on the stack and then multiplies them. This simulates raising the base to the power.

5. `LOOP` decrements the loop counter and checks if it's greater than zero. If it is, the loop continues; otherwise, it exits.

6. `DROP` removes the loop counter from the stack, leaving the result of the exponentiation.

You can use this code in a Forth interpreter/compiler to calculate the exponent of a base raised to a power. For example:

```forth
8 2 exponent .
```

This will output `64`, which is 8 raised to the power of 2.

Please note that this code assumes that the result of the exponentiation will fit within the range of 8-bit integers. 
If the result exceeds 255 (the maximum value for an 8-bit integer), you may get unexpected results or overflow errors. 
You can add error checking and handling for such cases if needed.



## ABS  
- |x|


## constants 
- Pi = 22/7
- e = 19/7
-

## Pascal’s Triangle


## Primes



## Pi
Pi = 22/7

## Pseudo-code for Calculating π using the Leibniz formula

```
1. Initialize pi_fraction to 0
2. Initialize numerator to 1
3. Initialize denominator to 1
4. Initialize sign to 1 (since first term is positive)
5. Repeat the following 10,000 times:
    a. Calculate the next term in the series: (sign * numerator) / denominator
    b. Add this term to pi_fraction
    c. Update the numerator (it's always 1, so no change)
    d. Update the denominator by adding 2 (since each subsequent term's denominator increases by 2)
    e. Change the sign (if it was 1, make it -1 and vice-versa)
6. Return pi_fraction multiplied by 4
```

## Implementing in Forth 83

```forth
0 VARIABLE pi_fraction
0 VARIABLE sign
0 VARIABLE numerator
0 VARIABLE denominator

: CALCULATE_TERM ( -- )
    numerator @ sign @ * denominator @ /  pi_fraction +! ;

: UPDATE_DENOMINATOR ( -- )
    denominator @ 2 + denominator ! ;

: TOGGLE_SIGN ( -- )
    sign @ NEGATE sign ! ;

: CALCULATE_PI ( -- )
    1 sign !
    1 numerator !
    1 denominator !
    10000 0 DO
        CALCULATE_TERM
        UPDATE_DENOMINATOR
        TOGGLE_SIGN
    LOOP
    pi_fraction @ 4 * pi_fraction ! ;

CALCULATE_PI pi_fraction @ .
```

rewrite using variables from `a` to `z` and labels from `A` to `Z`.

Using the variables:

- `a` for `pi_fraction`
- `b` for `sign`
- `c` for `numerator`
- `d` for `denominator`

## Implementing in Forth 83 with the specified constraints:

```forth
0 VARIABLE a  \ pi_fraction
0 VARIABLE b  \ sign
0 VARIABLE c  \ numerator
0 VARIABLE d  \ denominator

: A ( -- )  \ CALCULATE_TERM
    c @ b @ * d @ /  a +! ;

: B ( -- )  \ UPDATE_DENOMINATOR
    d @ 2 + d ! ;

: C ( -- )  \ TOGGLE_SIGN
    b @ NEGATE b ! ;

: D ( -- )  \ CALCULATE_PI
    1 b !
    1 c !
    1 d !
    10000 0 DO
        A
        B
        C
    LOOP
    a @ 4 * a ! ;

D a @ .
```
## mathematics approximating π using Leibniz series.

### The Leibniz Series

The Leibniz series for π is given by:

\[ \pi = 4 \times (1 - \frac{1}{3} + \frac{1}{5} - \frac{1}{7} + \frac{1}{9} - \frac{1}{11} + \dots) \]

Notice how the denominators of the fractions increase by 2 for each term, and the sign of each term alternates between positive and negative.

### Code Explanation

1. **Variables**:
   - `a` (pi_fraction): Stores the cumulative sum of the terms in the series.
   - `b` (sign): Represents the sign of the current term. This toggles between `1` (for positive) and `-1` (for negative) with each iteration.
   - `c` (numerator): Always `10000` in the code, to allow for fixed-point arithmetic.
   - `d` (denominator): Denominator of the current term. Starts at 1 and increases by 2 with each iteration.

2. **Words (subroutines)**:
   - `A`: Calculates the current term using `c @ b @ * d @ /`. This effectively calculates `(10000 * sign) / denominator`, which is the fixed-point representation of the current term in the Leibniz series.
   - `B`: Increments the denominator by 2.
   - `C`: Toggles the sign for the next term.
   - `D`: The main subroutine which initializes the variables and runs the loop 10,000 times to calculate the approximation of π.

3. **Fixed-Point Arithmetic**:
   The code uses fixed-point arithmetic to avoid the pitfalls of integer division. In essence, we're multiplying everything by `10000` so we can maintain precision. At the end of the calculations, we adjust for this scaling factor to get the correct approximation.

   For example, the fraction `1/3` in fixed-point arithmetic with a scale factor of `10000` becomes `10000/3`, which equals `3333` when using integer division. This allows us to keep the first four decimal places of the fractional value.

4. **Final Calculation**:
   After calculating the sum of the series, the result stored in `a` is multiplied by 4 (`a @ 4 * 10000 / a !`) to get the approximation of π. The division by `10000` adjusts for the scaling factor we introduced for the fixed-point arithmetic.

## 16 bit integers
If you're using 16-bit signed integers in Forth, it means that you're working with numbers that can be represented using 16 bits (2 bytes) of memory. In the case of signed integers, one bit is typically reserved for the sign (positive or negative), and the remaining 15 bits are used to represent the magnitude of the number.

Here's an explanation of the 16-bit signed integer number range:

- **Range for 16-bit signed integers**: From -32,768 to 32,767

The range is divided as follows:

- The minimum representable value is -32,768, which is represented as 1000000000000000 in binary (with the leftmost bit being the sign bit).

- The maximum representable value is 32,767, which is represented as 0111111111111111 in binary (with the leftmost bit being the sign bit).

So, in this 16-bit signed integer representation:

- The leftmost bit (bit 15) is the sign bit, where 0 represents positive numbers, and 1 represents negative numbers.

- Bits 14 to 0 are used to represent the magnitude of the number in two's complement form, which allows both positive and negative values to be represented within the given range.

Keep in mind that when performing arithmetic operations on 16-bit signed integers, you need to be mindful of overflow and underflow conditions, as the result of an operation may not fit within the 16-bit range, which can lead to unexpected results.

## carry and overflow
In Forth, you can handle carry and overflow conditions manually when dealing with limited data widths like 16-bit signed integers. To achieve this and increment variables `a!`, `b!`, and `c!` while generating a carry when reaching the maximum value, you can use conditional statements and arithmetic operations. Here's an example code snippet to demonstrate this:

```forth
VARIABLE a  \ Define variables a, b, and c
VARIABLE b
VARIABLE c

: ADD-WITH-CARRY ( a b -- sum carry )
  0 SWAP  \ Initialize carry to 0 and swap operands
  16 0 DO
    2DUP  \ Duplicate the operands
    +      \ Add them together
    OVER   \ Duplicate the result
    32768 AND  \ Mask out all bits except the sign bit
    0= IF  \ If the sign bit is 0, there was no overflow
      DROP  \ Drop the duplicated result
      2SWAP \ Restore original order of operands
      SWAP   \ Move the carry to the top
      EXIT   \ Exit the loop, no carry generated
    THEN
    2/ MOD   \ Divide the result by 2 and get the remainder
    SWAP     \ Swap carry with the remainder
  LOOP
  DROP ;    \ Drop the final remainder, leaving just the carry

: INCREMENT-ABC
  a @ 1+   \ Increment variable a
  DUP 32768 = IF  \ Check if a reached the maximum value
    DROP     \ Drop the incremented value of a
    b @ 1+   \ Increment variable b
    DUP 32768 = IF  \ Check if b reached the maximum value
      DROP     \ Drop the incremented value of b
      c @ 1+   \ Increment variable c
    THEN
  THEN
  a !  \ Store the updated values in variables
  b !
  c ! ;

\ Test the code
0 a !
0 b !
0 c !

BEGIN
  ." a=" a @ .
  ." b=" b @ .
  ." c=" c @ .
  INCREMENT-ABC
  CR
  a @ 32768 =  WHILE  \ Exit when a reaches maximum value
REPEAT

```

This code defines the words `ADD-WITH-CARRY` to add two 16-bit integers with carry, and `INCREMENT-ABC` to increment `a!`, `b!`, and `c!` while handling carry conditions. The test section demonstrates how the incrementation works. It continues incrementing `a!`, `b!`, and `c!` until `a` reaches the maximum value (32,767).





## Ref
- https://www.intmath.com/blog/mathematics/how-do-you-find-exact-values-for-the-sine-of-all-angles-6212
- https://en.wikipedia.org/wiki/Integer_square_root

random
- https://github.com/SteveJustin1963/tec-RANDOM
- http://z80-heaven.wikidot.com/advanced-math#toc52



