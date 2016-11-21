# Design notebook entry

## Last week's critique

Jeb's critique definitely reminded me of the important next steps in order for
my project to succeed. He brought up the possible feature of composing effects
in parallel and the fact that I should think of the syntax now in order to avoid
changing my current MVP's syntax. He also made sure I am not going to collect
technical debt - I had said that I want to just get my compiler to write C code,
even if it is not correct but he is correct that I should focus on writing the
proper code, even if it takes longer to get there. This is actually really
important for my project since I have not actually written tests yet and have
just been using "test programs" to see if it's correct (not good...): that is
a huge way that Jeb is impacting my project right now. 

In terms of changing anything about my implementation/syntax, I am holding off
until I plan my future features more completely but I will keep his message in
mind.


## Description

This week I got an MVP!!! Woo! I am now able to compile my language into C code
that creates effects on an LED strip. To get here, I managed to figure out a way
for all three parts of my compiler to communicate with each other, and they worked!
Once I got an MVP where all I can say is what color the strip should be and for how
long, I began adding more features to the language. I added the syntax and intermediate
representation for the following features:

- Cascade (send a single led down the strip
- Cylon (send 5 leds, where the middle one is the brightest (like an "eye"), down the strip)
- Rainbow (make the strip a rainbow color)
- A Rainbow color (theoretically will let the Cascade, Cylon have a rainbow color)

For those above features, I only worked on the Rainbow C code aspect. Working in Arduino,
I managed to get the Rainbow feature working so I am now in the process of having my
language do that too.

The last thing I did this week was actually make my LED strip and micro-controller.
This has nothing to do with Scala or my DSL but it is the ultimate way to test my
code for correctness and adds more to the project as a whole. It was a blast
soldering the wires and seeing my language produce arduino code that my controller
could read. 

(video will be inserted later)

## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

The most pressing issue is trying to figure out my future features, how they
will be called/used, and how to code them in C. I definitely have some issues
with my C implementation that I am testing in Arduino and most of my tests
have just been by seeing how it works on an actual machine but I need more
Unit tests of the code not just the end result. 

**What questions do you have for your critique partners? How can they best help
you?**

What do you think of my new features? Can you think of other effects users would
like?

Also, a possible parallelism syntax I have is to have someone create a parallel
block like so:

```
parallel:
   Set color Blue for 5
   Cascade Orange for 5
```
but a stretch goal could be:
```
Set color Blue for 5 \
Cascade Orange for 5
```


**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**

7-9 hours i think