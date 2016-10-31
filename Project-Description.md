# Project description

## Motivation

The motivation for the project is that there seems to be a surge in the popularity of owning LED strips 
and they are getting a lot cheaper but current ways to control them are quite difficult and require some
CS knowledge. I think that there should be a much easier way to create the "light shows" you want without 
the learning curve of understanding the C coding language. 

Additionally, most users of LED strip lights use the default remote control that comes with the lights because they don't 
know how to code anything better. This remote allows for a classic fade effect or just picking a color and leaving it there. 
To upgrade, however, someone would have to use a library for Arduino or Raspberry Pi that is written in C. They would have 
to know how loops and other control flow works and be very comfortable with all the syntax of C. For example, to create a 
function that sends a single color down the LED strip, someone would currently have to code:

```
// Cascades a single direction. One time.
void cascade(unsigned long color, byte wait)
{
    for (int i=0; i<LED_COUNT; i++)
    {
      clearLEDs();  // Turn off all LEDs
      leds.setPixelColor(i, color);  // Set just this one
      leds.show();
      delay(wait);
    }


}
```
To someone who codes quite often, it is comprehensible; however, to a more casual user, this quickly becomes confusing and 
is not natural. In fact, during a recent Hackathon, my partner and I tried to control LED's and found it difficult so even 
those with programming experience find it tricky. 

I believe that since the only way to interact with LEDs (other than the remote) presently is through C (well Arduino & C) so 
a language is definitely appropriate. A language also addresses the need better since it allows someone to easily compose 
smaller effects into larger compositions by nature of language design - many languages have the property of creating larger 
functions using smaller helper functions to organize code. Also, To create whatever design/controls a user likes, I think a 
language is necessary because there are many features to take advantage of that a simple user interface could not 
effectively handle.


## Language domain

The domain being addressed is those of LED strip users. This can range from "makers" to everyday people who just want to 
light up their environment. Right now I am focusing more on begginers - users who would struggle with C code - but I believe 
no matter what, it will be very useful to all users of LEDs who want to create cool designs (every user of LEDs?). 

In terms of current DSLs, the only ones I could find are very similar internal DSLs to C as seen above. They are definitely 
better than writing the base code themselves but writing code in C can definitely be tricky, especially for beginners. They 
definitely will influence design in terms of showing me what features I should think about including but I see their main 
use in guiding me on how to not be fluent so I avoid the issues I have with it. 


## Language design

One sentence: High level composition and control of LEDs. 
What I mean by this: I want to remove the idea of controlling specific LED's of the strip and instead provide various 
features that allow a user to control the strip as a whole - tell the strip you want a rainbow instead of making sure each 
LED properly changes colors in order with no errors. 

A program will be a collection of higher level actions that control the LEDs. These can be put together in building blocks 
that can be composed to build up larger programs. Next, when a program runs, it will gather information about how many LEDs 
are on the strip, what type of arduino to upload the code too (or what file to save the code too initially), and what you 
want to do with the LEDs. A program will take all this information and compile it into arduino code as the output. 
Eventually, it should be able to create an arduino build program that will be uploaded to your machine. 

I think that my program syntax (which could be like Label: [rules] etc. would lend itself well to a hash map data structure 
to store the labels but not sure).

Things that might (and will for some users) go wrong in this domain:

- Syntax errors. If a user types random characters in as a command, the user should be informed.
- Compile-time errors. If for some reason, the user inputs a string type for the number of LEDs, it will probably error and 
tell the user of their mistake.
- Run-time errors. If the user provides incorrect information (which type of arduino to install to) and the C code errors, 
there will be a run-time error which will be displayed to the user (hopefully clearer than C errors).


