# Design notebook entry

## Last week's critique

Jeb's critique really helped me get to where I am in terms of having an MVP. He thinks it is important that instead of having a very fluent and feature filled language, I should get rid of the fixed costs now and get in a position to create many features more quickly later. He also gave me some great advice on where to look for help with making a parser for the language. (Really really helpful, wish I saw it earlier). 

This feedback specifically helped get the project to a nearly done MVP state. I also hadn't considered that there could be a good resource on the web for creating a parser. This led to me creating a simple design for now that can be added on to and interated over later, **important**.



## Description

This week I had to make a some concrete decisions about 
how my final language will look and feel to the user. 
One important decision was how to signify a difference 
between an LED Effect (or composition of effects) and 
how the user wants to use the effect. For example, I 
can name an effect:

    Effect redBlue {
        Strip color Red 5
        Strip color Blue 5
    }

but how and when do I use it?? I answered this by 
creating a "Main effect" which is the LED composition 
that will ultimately be run on the arduino. This can be 
used as follows:

    Main {
        redBlue
        Strip color Green 3
    }

where we will use the previously described redBlue 
effect and then add a green color effect. 

Doing this also introduced the design decision to let 
the user use their personal effects meaning I had to 
give them a way to actually call a named effect. This 
is simply done by just writing the name of the Effect 
as seen above. 

An exciting milestone is that I am soo so close to my 
MVP. This is really importnt to me becuase once I have 
an MVP I can definitely add a lot of features to create 
an effective language before adding the harder 
features. The current issue is some bugs with how to 
build Scala, specifically some type errors (Type Num 
does not exist) and errors importing my AST but the 
base code is there. I am very excited to see this work 
soon (to some extent).

To recap, we can now (almost) create effects:

    Effect fun {

    }

put previous effects or a strip color effect inside it:

    Effect fun {
        redBlue   // previous effect
        Strip color Orange 9 // strip color effect
    }

and then tell the arduino to run the effect on loop:

    Main {
        fun
    }

!!


## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**


Right now the most pressing issue is to debug the errors and get my language 
compiling to some sort of C code. Even if it isnt necesarily correct at first, just 
getting the code to produce code will be crucial to adding the remaining features. 

Next, I plan on adding some really cool high level LED effects to my language but I 
not only need to determine what is the most fluent way to call these effects but 
also how to compile them to C code best.



**What questions do you have for your critique partners? How can they best help
you?**

What do you think of the current program syntax? Do you think it is fluent and 
expected? Are there elements that suprise you as not the best? Also do you have any 
idea why the type `Num` is not found? Im sure I can figure out this last one but 
its an interesting bug. 

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**

6-7 hours. Mainly focusing on how to combine the various parser aspects and 
debugging. 
