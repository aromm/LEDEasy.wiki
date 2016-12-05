# Design notebook entry

## Last week's critique

As per usual, Jeb's critique was quite helpful. He brought up two main points. 
Firstly, I definitely have some inconsistencies in my language. He pointed out 
that for certain functions, I specify how long it should last in the following 
manner: `<command> <color> for <duration>` but in other commands it was just `<
command> <duration>` which is not fluent. Also my lovely `Custom` keyword. Its 
less of an inconsistency and more of an annoyance to the language. 

Additionally, Jeb brought up my question about the parallelism syntax. He liked 
my proposition for it but brought up some deep concerns. What if a user wants to 
add an `Effect` to the parallel block? What about more than 3 (potentially many) 
parallel commands? These concerns add on to my own concern of creating 
parallelism using only serial code - sounds hard right? :). I definitely had not 
considered this. A user could define a very complex block of parallel code and 
it would be very tricky to handle it. Thanks to Jeb's help, I definitely felt 
that I had to make the design decision to not include this feature in my current 
implementation and instead focusing on other features that are more critical for 
the final week. This was crucial. Parallelism was a very pressing issue and Jeb, 
you definitely helped me "see the light." Also, I fixed the inconsistencies in 
my code! THanks for a great critique.

## Description

This week I decided to include two main features, color ranges and `Custom` effect loops. I also fixed some inconsistencies with the language and made it a little more fluent.

#### Color Ranges

Before this week, when using one of my built-in effect features, you could only 
define a single color or a rainbow color. This meant a `Cascade` could only be 
blue and when changing colors, you could only make it flash not fade. 


Now, however, we have color ranges. What this means is that we can now describe 
two colors - a start color and an end color - and we will fade between them in 
the designated time. For example, we can fade from blue to red in 3 seconds:
```
Set color Blue -> Red for 3
```
or we can even have a single led cascade down the wire strip changing from 
periwinkle to orange in 4 seconds:
```
Cascade Rgb 204 204 255 -> Orange for 4
```
Naturally we can still call a command with just a single color as such:
```
Cylon Red for 9
```


The syntax, in case you have not figured it out, is as such:
`<command> <startColor> -> <endColor>`. This was a very important design 
decision for this week. I was between three ideas. First, allow a user to 
create a color range variable as such:
```
range x = Blue -> Red
```
but that would have required creating variables so I decided against that. I 
also thought of a way similar to my current syntax:
```
<command> <startColor> to <endColor> 
```
but I just liked the arrow idea more :).

#### Custom effect loops

First off, thanks to Jeb's critique we now call a `Custom` Effect by just using 
the effect name. Additionally we can add a repeat to an `Effect` meaning that 
it will run that effect that many times as such:
```
Effect myEffect {
    Set color Red -> Blue for 5
    Set color Blue -> Red for 5
}
Main {
    myEffect times 7
    Set color Orange for 3
}
```
will call `myEffect` , which fades from red to blue and back to red, 7 times 
before eventually setting the color to orange. 

#### Misc Changes

I already talked about now calling an `Effect` by just its name but also we now 
set the duration of a command for all commands by saying:
```
<command> <color> for <duration
```
I also made a bash script that runs the compiler on a provided file name so the 
user doesn't have to know sbt.


## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

Right now I just really want my language to be able to build and upload into an 
Arduino. This requires me looking at the Command line Arduino Builder and 
seeing how possible that is. It could be a challenge (or not work) but it would 
be really nice.

**What questions do you have for your critique partners? How can they best help
you?**

Obviously I would like to know your opinion on my added features and their 
syntax. Additionally, I am curious if you can think of any interesting/new/
important add ons or features that you think my project needs. An example of 
this would be a way to set the background color for an effect or something. 

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**

11-12 hours I think.