# Language design and implementation overview

## Language design

My language is designed to be very useful for users of all backgrounds. 
It has a natural language where users create custom effects and type in
commands. The motivation behind making it natural is because I think it
will be easier to pickup initially. Additionally, the commands are fairly
simple: there are only 4 of them and you just need to give a color and duration.

The essence of my language is that you can be very custom with making your
own effects and then composing them easily together with other effects as such:

```
Effect effect1 {
    Set color Blue for 5
}

Effect effect2 {
    Set color Red for 1
    Custom effect1
}
```

As we can see above, we can compose two effects together to make one bigger more
exciting effect. We can also see that my language is describing what should happen
to the strip: computationally my language takes the user's strip descriptions and
outputs the Arduino/C equivalent of it, using the Arduino LED internal DSL made by [Adafruit](https://github.com/adafruit/Adafruit_NeoPixel). 

Above we also see the only sort of control structure in my DSL. I want to keep it
simple so there aren't any loops or other control structures but there are `Effect`
blocks for controlling the ordering and composition of light effects. 

So to sum it all up, users write a program in my language by creating custom `Effects`
and adding their own LED strip describing commands. Then my language takes their file
and outputs the Arduino/C equivalent of it for uploading to a micro-controller.

#### Error handling
My program currently has no error handling. There is some basic scala parser errors
when the parser combinators fail but nothing else really. This is definitely a weak spot
and not user friendly :(.


## Example computations

First lets start with a basic example computation:
```
Main {
   Set color Red for 3
}
```

This will simply set the color of the strip as red for 3 seconds.
Now we can get more complicated:
```
Main {
   Set color Red for 3
   Set color Blue for 4
}
```

Here we will infinitely swap between the colors red and blue at 3 then 4 seconds respectively.
Now let's make a custom effect:
```
Main {
   Set color Orange for 2
   Custom blueRed
}

Effect blueRed {
   Set color Blue for 1
   Set color Red for 1
}
```

The above program will simply flash between the colors Orange, Blue, and Red. What is different
and fascinating is that we made our own custom effect to do this. The user can thus write
many effects and compose them together or transfer them between Light effects! Hopefully, there
will be more to come here as well but it is still really great!

## Language implementation

I decided to go with an external language. If I was to pick an internal language it would have to
be in Arduino/C and I don't want that. Additionally, I really wanted complete control over the syntax
and that is much easier in an External Language. Now that I knew I was making an external language, I
decided to chose implementing in Scala for its great Parser Combinators, the fact that I want to learn
something new, and that we had been learning about case classes and stuff in class and wanted to take
advantage of them.

As I discussed above, most of my syntax design decisions have been made to make everything as easy as
possible for the user. I made the language natural and when writing commands the wording makes sense.
Saying `Set color <color> for <duration>` is how I would tell someone else to set the color for something
and I think the user will appreciate that. Also, one hard decision was to have a `Main Effect` and the
`Custom Effects`. I kind of thought that having a main effect was repetitive and useless: the language
should just use the other effects or run things without using a `Main` block. Sadly I felt this was
necessary because Arduino code is all run in a `void loop() {}` method which infinitely loops and I
needed to know exactly which of the user's code should go into the Arduino `loop`. This required a way
of specifying the important `Effects` and I do this with the `Main Effect`.

### Architecture

User commands  ->   Parser   ->   AST   ->   Compile to Arduino   ->   Uploadable Arduino File 