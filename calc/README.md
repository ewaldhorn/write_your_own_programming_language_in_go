# CALC

This is my take on *CALC* by *Norman E. Smith*, as in his book, **Write your own programming language using C++*, 2nd edition, published in 1996. The original book obviously used DOS-era C++, which, while great at the time, doesn't translate so easily to *Go*. As I use Go for most of my work, I thought this is a nice exercise to expand my lower-level Go knowledge a bit.

## Why

My Go is rusty, it needs a refresh at a lower-level than what I'm currently working at. Hence this project. Besides, a scripting language that I can embed inside Go has some potential for both enterprise grade work as well as my more casual dev like the games and graphics apps I love building for the web.

## What is CALC

CALC, as designed by the original author, is loosely based on [*Forth-83*](https://www.forth.com/resources/forth-programming-language/). CALC is a smaller version of *Until*, which is the second project in the book. It's basically a RPN Calculator, so arguments come before operators:  To sum **1** and **2**, you'd write **1 2 +**.  RPN's are simpler to implement, since brackets and operator nesting is not something you need to be concerned with.

Operators in CALC are space-delimited and case-sensitive, to keep things simple. I might take some liberties along the way though, and, for example, remove the case-sensitivity if it annoys me.  I'm not trying to recreate a faithful experience, the goal here is to deepen my Go knowledge more than anything else.

## CALC Keywords

CALC supports the concept of *macros*, so it has a number of reserved keywords:

- hello
- next
- for
- print
- endif
- else
- if
- {
- }
- funct{
- help
- exit
- do_loop
- do_do
- .quote
- quote
- branch
- Obran
- mod
- .s
- abort
- 3
- 2
- 1
- 0
- macros
- drop
- get
- put
- \*
- \/
- rot
- dup
- swap
- \?
- \+
- \-
- \<
- \>
- \-
- cr
- print
- constant
- variable
- lit
- create
- i

## Macros

CALC supports macros. With them, you can create mini-programs, like:

```forth
funct{ Hello_World
." Hello World!"
}
```

Or:

```forth
funct{ 1-to-n        (n --- )
for
  i                  ( get loop index )
  1 +                ( add 1 to it )
  print              ( print the value )
next                 ( close the loop )
cr                   ( carriage return for a new line )
}                    ( end macro )  
```

You'd call this macro with: ```10 1-to-n```, I think. But this is going to be a fair bit of work to get going it looks like.
