Critique by: Jeb

Wow, great work this week! You're language is definitely getting more consistent and fluent. I love
the new features you've added, especially the ability to loop/repeat an effect. This is a huge win
for the user, and it is accomplished in a way that strikes a perfect balance between generality and
specificity. It is general enough to apply to any kind of effect in any setting. But it doesn't have
the power of, say, an arbitrary `for` loop &mdash; which is desirable for a DSL, since we generally
want to avoid feature creep. It would have been easy to make this feature too powerful or not
powerful enough, but I think you nailed it.

The color ranges are also nice, I think this will give the user a lot more freedom to create their
own interesting effects and extend the language, since they can not only combine color ranges with
the built-in effects, but it seems they could also utilize the ability to fade between colors in
itself in interesting ways.

I hope you can get the automated Arduino build working, that would be really cool. However, if it
turns out to be tough to implement (I think I tried to do something similar once and couldn't
figure it out) then I wouldn't recommend spending too much time on it, given that we have under a
week left. I would focus on some of the things we talked about in class on Monday, especially adding
documentation and examples to your repository. Those two things would go a long way towards
improving the first-time user's experience. Granted, the automated build would also make the
language more convenient to use, but I would argue that that is merely a convenience while
documentation, or at least examples, are a necessity.

In answer to your question, while I can think of a lot of features that would be cool, background
color included, I think given the small amount of time we have left it would be better to focus on
documentation and examples first. Once you have things set up so that a new user could get started
installing the language, writing a program, and deploying it, and if you still have time left, then
you could think about adding some more language features.

Edit: Another helpful UX feature, in addition to documentation and examples, is error reporting. For
example, what happens if the user tries to set the color to an invalid color (either a name that
doesn't exist or rgb values outside [0, 255])? What happens if they use a custom effect that is
undefined? Do they always get a clear and helpful error message? You may have already done this, but
it's not something we've talked much about so I thought I'd mention it here.
