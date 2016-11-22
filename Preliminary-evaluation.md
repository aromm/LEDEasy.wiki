
## Design Evaluation

To evaluate my language design, I have user tested the fluency
and self-tested the correctness for the current features.

For User-Testing, I initially started with having a friend glance
over my language for fluency and readability. She has no knowledge
of the domain and that was clear when she did not understand what
the features really did. Higher level effects like `cascade` and
`cylon` were confusing and definitely not obvious. Otherwise, she
really liked the general layout and thought it seemed very easy to
do something with LEDs (which made me really happy!!). Additionally,
I had my critique partner Jeb try and write something in the language.
This was super useful! by now he has some knowledge of the
domain yet he still thought commands like `cylon` are not predictable.
He also helped me find a ton of little issues with the language like
inconsistencies with how the length of an effect is defined.
Some things Jeb liked was that it was readable and overall made sense.
Also that the features to be created seemed useful and fun.
Some critiques were the inconsistency mentioned above and the fact that
to "call" a previously made effect, the syntax is `Custom <effect name>`
but that it would be a lot nicer to just use the effect name. Also,
he thought it would be super useful to have parallel commands (two
cascades going at once or setting the background color for a command)
and that is definitely something I want to look into. 

In terms of self-testing, I have just been creating many test programs,
mainly since they are really fun, and using that as my main tests. I
sadly do not have unit tests yet and is something I really need to do.

## Evaluation plan Revisit

My evaluation plan said I should would use small language changes,
avoid weird "hacks," have users test my code, and do Unit tests.
Sadly I haven't done the last one but I have definitely stuck to those
evaluation ideas. I learned a lot from these tests including finding issues
with the effects naming, how to call a custom effects, and missing
features. I have yet to make the changes yet but they are going to
be important steps for future planning.

One issue that I haven't run into trouble yet but might is with allowing
the user to run multiple commands at once (parallelize the code). The
problem is that I have a syntax currently that is nice and works but
when coming up with the syntax for parallel commands, I will have to
make sure it does not negatively impact the currently designed syntax.
For example, using braces might not be the best syntactic sugar since
it is so important for my `Effects` syntax. 

## What's Left?

The following features are left (not all may be completed):

- Implement additional high level features: This includes `Cascade` and `Cylon`
  as mentioned above and other features like `Flash` and `Fade`. These are important
  to give the user in order to create a really nice LED effect.
- Color ranges: I think it would be neat if the user could describe color ranges
  instead of just a single color for these effects. For example, having a
  Cascade of leds change colors from Blue to Red instead of just being a single
  color.
- Parallelize: Allow the user to run multiple effects at once. This could be like
  two cascades of LEDs or a cascade of LEDs with a background color etc.. I am not
  sure how to properly do this (Arduino doesn't have threading so running two features
  at once will be tricky) but it might just be allowing the current features to have
  additional but optional parameters that provide more functionality.
- Build into Arduino: Right now the project creates an Arduino file that can be easily
  (one button click) uploaded to be run but it would be so cool if my program could
  automate that process for the user.
- Individual LED Control: If I decide to let the user do this, which I don't think I will,
  then I would have to also allow the user to loop over the LEDs and have other controls
  in order for it to be useful. If I got this working, then pretty much anything I could
  say in Arduino, I could say in this language!
