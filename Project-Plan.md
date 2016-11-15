# Project plan

## Language evaluation

The overall goals for my language will be realized if it can effectively control leds, make cool LED effects without much 
difficulty, and can build straight to arduino without the user having to do anything.

To accomplish my goals in language design, I will have to constantly be evaluating it. I think using a very agile based 
development cycle with smaller changes will help me evaluate my design and change it more easily should I find an issue. I 
also really want to integrate user testing. For example, someone with little LED experience should try and code in my 
language and in the DSLs that already exist. Hopefully, they will realize my language is easy and makes sense but I am sure 
to get great feedback. This is especially useful if it is a beginner testing the designs. 

To ensure high quality implementation I will stick to a strict coding/naming style (camelCase, indentations, may-or-may-not 
give everything types), will ask for questions from my critic about implementation choices, and will look for the best 
practices of a language instead of weird "hacks."

## Implementation plan

We have 6 weeks and this is my ideal plan:

**Week 1**: Determine host language. Prototype and test language design ideas.
Deliverable: Prototype of language syntax. What host language I will use. 

**Week 2**: Complete general language design. Implement some arduino/C for the semantics section (general functions I will 
need). Begin representing a small portion of features in AST and Parser. I should have the LEDs and arduino by this point to 
test with!!!
Deliverable: A language that can take in very few LED actions and output them into arduino code. Perhaps just a single color

**Week 3**: Continue to add features to the parser, AST, and semantics section equally. The idea is that the entire language 
will grow together instead of focusing on one aspect at a time.
Deliverable: I imagine a few different features - rainbow, wave, cascade, singleColor - can be used to create arduino code.

**Week 4**: Iterate: with new features thought out, create C code for semantics, create AST to represent it, create Parser to 
try and say it (close to all features if not all!). Additionally, I would like to have some basic user testing done here.
Deliverable: New features to be applied to LEDs. Feedback from user testing.

**Week 5**: Alter language design based on user feedback. Hopefully complete all features' semantics, parsing, and AST 
representation.
Deliverable: Complete compiler DSL that takes in programs written in my language and outputs Arduino code!

**Week 6**: Have the DSL compile, build, and upload directly to an arduino with no middle step. Package this all together!
Deliverable: A complete DSL where you can plug in an Arduino, write some simple code, and sit back and enjoy the LED show 
you design. Easy, right? 

Throughout the process there will also be testing and time spent thinking about how to best represent this language.


## Contingency plan

Some of the more predictable obstacles will be:

- Unable to build directly to arduino. This could arise if arduino doesn't have a tool for outside programs to use in order to upload code to an arduino. I have looked around and there does seem to be something but the exact usage is yet to be understood. To look out for it, I plan on researching a bit more; however, if worst comes to worst, my DSL outputs arduino code which the user just copy/pastes into the arduino IDE. 
- Creating the semantics is challenging and "buggy" because it is in C and definitely can be a challenge sometimes (hence 
the point of my DSL..). I have already started trying to overcome this by writing some code that does effectively control LEDs. I also want to start writing the semantics part early so that I have ample time to get any bugs out of the way.
- The issues that arose in the Piconot project - issues understanding the host language properly, understanding how to actually represent data in the host language, etc.. - come back to haunt me. To overcome this obstacle, I will have to make sure to attend office hours when I am struggling and to look at proper ways of completing the Piconot project in order to better understand my team's mistakes. The work around could definitely be switching to a language I know better for my host language but I think the previous ideas will suffice. 
- Trying to create too many features at once leads to confusion and less complete features. By just doing a feature or two at a time but completing all aspects of the feature, I will be forced to overcome this obstacle; however, it could still be an issue if I let myself get out of control trying to create tons of features. #MVP (Minimum Viable Product).


On a side note, the way I talk about C, I make it sound like a nightmare. I really dont think its that bad but it can have annoying bugs and those could really waste my time. 

## Teamwork plan 

*If applicable*

*It's not applicable*