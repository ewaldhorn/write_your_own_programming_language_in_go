# Write your own programming language in Go

Folks are often surprised to hear that one of the most influential books on my career, is one they've never even heard of. It's an obscure little book called **Write your own Programming Language using C++** by *Norman E. Smith, CDP*, second edition, published in 1996 by WordWare Publishing Inc.

I snagged a copy at a book sale in 2001, I believe, and spent weeks working through the book. It helped me understand C++ better but, more importantly, opened my eyes to the possibility of writing my own programming language. Over the next few decades, in various jobs, I used this language to simply my life, add enhanced features to solutions I was working on and even to solve problems like bringing old code back to life, so to speak.

![Book](./title_book.jpeg)

## What I aim to do

In his book, the author, Norman E. Smith, creates two programming languages: **CALC** and **UNTIL**, using C++. My plan is to recreate CALC, at least, using Go, instead of C++. The idea is to refresh my Go knowledge a bit before a large enterprise project. Since I can't work directly on what the project will involve, I needed to find an interesting a slightly challenging project and this is what I settled on.

## Why bother

That's a good question. Writing your own programming language is something that most of us developers neither consider nor need. And that's been my experience in close to 30 years of development. Yet, I *have* worked on projects where having a custom programming language, usually embeddable in something, just makes life easier. A battery management system with a lot of options and configurations became a lot simpler config-wise once we had a simple script instead of a config file. In another scenario a supply-chain management system needed complex routing rules, rules that could not be hard-coded, but that were difficult to express in config settings. So, a simple scripting language once again proved to be the easiest way to make this process dynamic.

Still, even if you build this knowledge, you might never have the opportunity to apply it. So the question remains: Why bother? The great value, for me at least, can be found in how you need to learn to think. Using a programming language can be challenging enough... But *interpreting* that language and *making it do the right thing* can be much harder. You naturally learn more about the programming language you use, at a lower level than what most folks tend to. Those foundational skills will absolutely help you become a better, more rounded developer. I speak from experience when I say that every time I built a scripting language, my knowledge of programming, algorithms and systems design improved. It had to, I was forced to deal with scenarios and code I'd normally have never touched. And if you really love development, you most likely love the process of learning and becoming just a tad bit better at it along the way.

### CALC

CALC is a simple calculator language, and thus a pretty nice place to start. I'll be building it in the [CALC](./calc/) directory.

### UNTIL

UNTIL is the UNdocumented Threaded Interpretive Language, which looks a bit like Forth, and a natural next step in upping the challenge once CALC is working.
