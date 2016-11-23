Critique by: Jeb

Wow, sounds like you're making really good progress. Congratulations on getting a working MVP,
that's a big step! I only really have two things to say this week. The first is a comment based on
our discussion in class on Monday, and the second addresses the question in your notebook entry.

Seeing your project working and generating code and lighting up LEDs was really cool. However, it
seems like there's just a couple loose ends in your design/implementation so far. For example, there
were some inconsistencies with how the user can specify times, and it would be nice to get rid of
the `Custom` keyword. I'm not sure to what extent these are design choices and to what extent they
exist because they made the implementation easier. And so I'm not sure how best to prioritize these
issues as compared to adding new features like parallelism. If nothing else, it's something to keep
in mind and not forget about as you go and implement more features.

To answer your questions, I think the features you have so far and those that you have planned are
pretty cool. I'm excited to see wave and cascade especially. Your parallel syntax looks nice as
well. I think I prefer the first one:
```
parallel:
   Set color Blue for 5
   Cascade Orange for 5
```
since it's more explicit and I believe more readable. My only concern is with the flexibility of
this syntax. I'm assuming the block above says something like "set color blue and cascade at the
same time". I could then imagine generalizing this to have 3 or more effects in the parallel block 
(although I don't know how much harder that would be to implement). But what if the user wants
something more complex to be a unit inside the block. For example, what if I want to run cascade in
parallel with an effect like
```
Set color Blue for 2.5
Set color Red for 2.5
```
I could always just define a `Custom` effect that does that and then call it from within the block.
But if I'm only going to use that effect once, I might want to define an anonymous effect which only
exists within the parallel block. You'll have to decide if that's actually a use case that anyone
would care about, and if the added flexibility is worth the cost of probably having to make the
syntax more complicated.

Great work! Keep it up!
