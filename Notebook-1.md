# Design notebook entry

## Last week's critique

Jeb's critique was definitely a useful reminder of our conversation and helped
me understand what aspects of my project to focus on. Specifically, the importance
of getting a minimum viable product and trying to put more focus on fluency. I
really felt the part on fluency was quite important because I was originally thinking
of that as more of a stretch goal but maybe I should be focusing on it way more
than I was considering. 

The point about the MVP vs. stretch goals is actually the reason that this week I just
tried to create a way to change the color - no bells & whistles. That goal may not have
succeeded as much as I would have liked but there was still progress at least :).


## Description

Design decisions:
- Chose basic syntax style of functions called `Effects`
- Created a way to represent a change of the strip color
- Tried to create an abstract syntax to encode these features
- Created a few built in ways to represent Colors including RGB
- Don't fully understand how to combine the Parser, Semantics, and AST together. 
- Have some good C practice programs / semantics parts

My Current design is something like this:
```
Effect RedBlue {
    StripColor Red 5
    StripColor Blue 3
}
Effect BlueGreen {
    StripColor Blue 2
    StripColor Green 8
}

Main {
    BlueGreen
    RedBlue
}
```
which would create an LED effect that goes from blue -> green -> red -> blue -> loop to first blue again.
You can also run a test of an Arduino program I made [here!](https://circuits.io/circuits/3054110-neopixel-assignment-test)


## Questions


**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

I really need to make design decisions on how many LED Effects to implement.
I found a list of some important ones being:
- Fade
- Strobe
- Cylon (larson scanner)
- Twinkle
- Random color 
- Rainbow
- Cascade (a wave)
- String Color
- MultiThreading...
- Single Led Control
- Make a color range

I also have the implementation issue of not fully understanding how to connect the code
that will be created in the Parser, AST, and Semantics sections. They seem really
disconnected but I am sure I can look at people's code to figure it out. 


**What questions do you have for your critique partners? How can they best help
you?**

I have the question of which of the above features you think are the most important
to focus on right away. Also, if you have any advice on where to look for help
combining the Parser, AST, and semantics sections, that would be great!

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**

I think I spend around 5 hours of work this week on the project but I definitely
could have created a better Scala infrastructure in this amount of time. 