# Final Writeup

## Introduction

My languages domain is controlling LED strips. These lights have recently 
become  cheaper and trendier with multiple dorm rooms on campus being lit 
with at least 5 meters of them (my room has ~15 meters..). Currently to 
control LED lights in the domain, someone without computer science 
experience uses a simple remote that can change the color as can be seen 
in this [video](https://www.youtube.com/watch?v=AXjKZ15-qTM). 

If you want to have more control over your LED compositions you have to 
use a micro-controller, like an Arduino or Teensy, and program them in 
the Arduino language, essentially C. C is quite complicated and while 
there is an [Arduino LED Library](https://github.com/adafruit/
Adafruit_NeoPixel) you still have to program in C. This is not easy. In 
fact, C programming is just difficult without some training. 

That is the motivation for my DSL LEDPlusPlus. I provide a platform for 
beginning LED programmers who don't know C and want an easy way to 
program LED compositions. Even for computer scientists, my DSL is still 
very useful for quick creations and the language can be composed to make 
more complex light shows.

Thus, my language is good for this domain because it acts as a gateway to 
the world of micro-controlled LED light shows - and all its fun! - 
without having to directly program in C!!

## Language Design Details

Programs in my language are a description of the high-level LED actions you want to see. This is done by typing in various commands, the color, and the duration as such:
```
set color color = blue time = 5
```
which would set the strip color to blue for 5 seconds. Now you might notice that my syntax is very natural. This is one of the key differences between my language and the C alternative. Whereas one used to have to understand C syntax, if statements, for loops, and how to pass a parameter, now there is a natural and easy to pick up language. One aspect that really helps is how parameters are set. Instead of a C-style parameter pass like:
```
setColor(BLUE, 5)
```
where you have to know which one is for color and which is for time my syntax lets you pick the order by labeling the value as such:
```
cascade time = 3 color = orange
```
My syntax also doesn't care if you capitalize or lower-case a letter so you can pay less attention to syntactic sugar and more to your LED design. One really unique aspect about my syntax is how powerful a single command can be. With just the `Set Color` command, you can make the strip a rainbow: `Set color time = 5 color = rainbow`, make the strip one of the 140 w3 [standard color names](http://www.w3schools.com/colors/colors_names.asp): `Set color time = 1.2 color = OrangeRed`, make the strip any RGB value: `Set color time = 4 color = rgb 012 123 234`, or make the strip fade along a range of colors: `Set color time = 2 color = Blue -> rbg 255 122 0`. The aspect of "color ranges" where you can give two colors and it describes all the colors between them is really cool. 

Now you may be asking, what actually happens when this program runs? 
Well first, the script takes in the location of your `.lpp` file and runs my DSL Compiler on that file. 
It then reads the commands in that file, which are descriptions of the LED strip high-level actions, and compiles it into Arduino C code. When compiling, commands are first parsed to understand what the user is trying to say. It is here where any error handling occurs. There definitely is not much error handling but if the user enters an incorrect command then it will output what was expected. For example if I type:
```
set color color = R time = 6
```
it will output `failure: 'rainbow' expected but 'r' found`. Now that 'r' may not be for "rainbow" but it is still an option and helps the user understand what went wrong. After parsing, the commands are pretty much mapped to its relative C code so no internal Data structures are required other than case classes to store the command data. This is mainly because the user does not really "create" data they just describes what should happen. 
What the user can create is `Effects` which are small collections of the languages commands that can be used in other `Effects`, or in the `Main Effect`. They can even be repeated to make repetitive effects easier to create.
After mapping the DSL commands to C, my program takes the user's input of what file to compile (`filename.lpp`) and outputs the Arduino file at `filename/filename.ino` which is a completely functional and ready to upload Arduino file. 

To better describe my language, I will provide a few example programs with comments after.

#### Sample Programs

```
Led count 30 pin 15 // define the micro controller needed data

// This effect will fade from red to blue then back to red in one second
Effect fadeRedBlue {
    set color color = Red -> Blue time = .5
    set color time = .5 color = Blue -> Red // you can say time or color first
}

// This swaps from a flowing rainbow to a static rainbow
Effect rainbowsss {
    Rainbow time = 2
    set color color = rainbow time = 2
}

// A cascade is a single led going down the strip in the allotted time
Effect scaryRainDrops {
    cascade time = 2 color = rainbow // the led color will change as it goes down the 
                                     //strip to be every color of the rainbow
    cascade time = 1 color = White
    cascade time = 1 color = Blue
    cascade time = 1 color = Blue -> Red // as the led goes down the strip it will fade
                                         // from Blue to Red color
    cascade time = 1 color = rgb 0 101 255 -> rgb 255 101 255

    scaryCylon times=3 // loop the scaryCylon effect 3 times
}

// A cylon is like a larson scanner. It is taken from the
// Battlestar Gallactica Cylon humanoid robot's eyes. AKA
// it is a group of 5 LED's that go up and down the led strip

Effect scaryCylon {
    Cylon time = 2 color = Red // it is watching you..
}

// The main effect is what the arduino will actually run on infinite loop
Main {
    rainbowsss
    scaryRainDrops
    fadeRedBlueRainbows times = 10 // looks like a heartbeat
}
```


## Language Implementation

The language implementation for my external DSL was done in [ScalaLang](https://www.scala-lang.org/) which I primarily chose because I wanted to learn more about the language and we had practiced a lot with it in the class earlier. Specifically, I really liked Scala's Packrat Parser combinator library and that Case classes were a really easy way to represent the abstract data. As I mentioned, my language is external: I want it to be easy to use for beginners and for the user to avoid coding in Arduino/C so an external DSL was necessary. 

This is the way my DSL is organized:

#### Script
To actually compile the user's `.lpp` file the user runs a simple bash script:
```
$ ./lpp.sh <filename.lpp>
```
which takes in the filename to run:
```
$ sbt run ledplusplus <filename.lpp>
```
and thus run the scala code. 

#### Parser
When it starts running the scala code, it gets the `.lpp` files contents and passes it to the parser. The parser relies on Scala's Packrat Parser combinators with the following grammar:
```
program = List(stmt)

stmt =    Main { List(expr) }
        | Effect <name> { List(expr) }
        | Led count <number> pin <number>

expr =    Set Color color = <color> time = <number>
        | Set Color time = <number> color = <color>
        | Cascade time = <number> color = <color>
        | Cascade color = <color> time = <number>
        | Cylon time = <number> color = <color>
        | Cylon color = <color> time = <number>
        | Rainbow time = <number>
        | <name> times = <number>

color =   Red
        | Orange
        | etc.. for all w3 colors
        | rainbow
        | Red -> <color>
        | Orange -> <color>
        | etc.. for all w3 colors
        | rgb <number> <number> <number>

name = String
```

this parser takes in the data taken above and then turns it into the intermediate syntax.

#### Intermediate Syntax
As described above, the parser transforms the given data into the intermediate syntax. I loved Scala for this part because I got to use `Case classes` and `objects` to easily represent the data for my semantics section to use.

#### Semantics

After creating the Abstract syntax tree I go through it and create the Arduino C code for each section. To create the C code, I essentially creating a mapping between AST and C:

For the `Stmt`:
- The `Main` effect represents Arduino's `void loop(){}` section which is the section of code that the micro-controller actually runs on repeat.
- An `Effect <name>` creates a `void <name>(){}` function that will run the effect's body's code.

For the `Expr` all commands go through a very similar process. For example, `Set Color <color> <duration>` will actually just run a pre-made Arduino function with the designated color and duration passed to it. To represent the many color representations, I use a wrapper function and optional arguments to tell if I have passed two colors to the function. If I have then I run a function that will slowly increment the startColor to the endColor based on the duration. Additionally, I represent a rainbow color with a `-1` value. To know which color of the rainbow to use, there is a C function that maps 192 colors of the rainbow to a relative point on the LED strip - which adjusts based on strip length. 

The main trick with my implementation is that the Scala code just stores lots of functional C code to actually do the "heavy-lifting." This works better because the Arduino code must work in real time - we couldn't get the rainbow functionality using Scala code since it must change color as the arduino runs. 

## Evaluation

Time to look back. As far as DSL's go, I think my language is super DSL-y. It operates in a very specific domain, has no control structure, is very natural, and only describes high-level actions for the entire LED strip. Basically, it does not give the language user lots of power over specific aspects of the language but instead lets them have powerful yet simple commands for the LEDs.

I am super pleased with how easy it is to write some incredible LED effects in my language. The fluency definitely makes sense to me and the user has a lot of control over the color for a given command. Obviously anything with a command created for it is trivial but even creating a heartbeat fade between two colors is easy as I showed in the example program. 

While this is easy to do, there are somethings that are impossible which I wish would be possible. Right now, when doing a `Cascade` or `Cylon` all of the strip will be blank except for the cascading LED. Also, you can only have one cascade instead of multiple going in any direction. I really wish that I had implemented a parallelism feature where you could put multiple commands and it would run them all at once. Sadly, due to the fact that micro-controllers are single core, this would be very difficult and never happened :(. This aspect was definitely one of the main areas I ran into trouble. I think there were just a lot of other features I wanted too and not enough time for me to do them. The other big problem was that I never was able to take the `.lpp` file and build it directly on to the arduino controller. I am able to build code and then let the Arduino IDE do that but it would have been nice to directly build and upload to the controller. The larger vision for my language would definitely implement parallelism and would also let the user have power over a single led - and thus would require for loops to control many leds. This way there would be essentially no difference between what you can do in my language and what you can do with the internal Arduino LED DSL.

Looking back at how I would evaluate my code, I used a lot of the tools. I mentioned that for implementation I would use best practices and would focus on writing good Scala code, which I definitely think I did. For evaluating the quality of my language I mentioned using Scala tests and User-tests. Sadly I never got to make Scala tests (which I think is not good programming practice...) but I did do a tonnnnn of user testing. After getting an MVP for my language, I was having so much fun making LED compositions that I got all my friends to make some too. I even setup 5 meters of LEDs outside my room and for a few events/parties I created custom Light shows for the night. Some times I even had friends design that nights show. In fact, if you ever stop by West 401/403, you can see the current LED show! 

While I did not implement the more robust computer testing, my excessive user-testing did feel like an adequate replacement. I found many bugs using this but also got feedback on what was easy and what wasn't. Even some fluency improvements. One key thing I gained from these was the importance of `Color Ranges` and that custom `Effects` should be repeatable. The later was because we often wanted to do a certain fade between two colors very quickly and multiple times like:
```
Effect blueRed{
    set color color = blue -> red time = .3
    set color color = red -> blue time = .3
    set color color = blue -> red time = .3
    set color color = red -> blue time = .3
    set color color = blue -> red time = .3
    set color color = red -> blue time = .3
    set color color = blue -> red time = .3
    set color color = red -> blue time = .3
    set color color = blue -> red time = .3
    set color color = red -> blue time = .3
    set color color = blue -> red time = .3
    set color color = red -> blue time = .3
    set color color = blue -> red time = .3
    set color color = red -> blue time = .3
    set color color = blue -> red time = .3
    set color color = red -> blue time = .3    
}

Main {
    blueRed
}
```
but that is not readable and the user doesn't really understand how many times this is happening. Instead I discovered the custom `Effect` repeat idea so the above code now becomes:
```
Effect blueRed{
    set color color = blue -> red time = .3
    set color color = red -> blue time = .3   
}

Main {
    blueRed times = 8
}
```

















