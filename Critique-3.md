Critique by: Jeb

I do like your syntax; it seems to give the user a very simple way to compose
effects and build up more complicated ones. It's actually very similar to my
syntax for composing audio effects, yet another similarity between our
projects.

My only remark involves running effects in parallel. We've talked a few times
about possibly adding the ability to run two effects at the same time. Obviously
this would be a feature to add much later, after the MVP is working. However, as
you think about your syntax, I do think it would be good to have some idea of
what this parallelism would look like (assuming you're committed to including it
as a feature). There's no reason that I can see to plan it out exactly just yet,
but it would probably good to at least convince yourself that you'll be able to
add it onto your existing syntax nicely. The scenario you want to avoid is one
in which you discover later that the parallel syntax is incompatible with your
existing design, forcing a redesign of the entire syntax to accommodate the new
feature. The same goes for any feature you're not implementing yet, but that
you're reasonably confident you will want to add at some point.

In your notebook for this week, you wrote
>Right now the most pressing issue is to debug the errors and get my language
>compiling to some sort of C code. Even if it isnt necesarily correct at first,
>just getting the code to produce code will be crucial to adding the remaining
>features.

It's great that you are committed to building an MVP and then iterating to add
features. I would caution against rushing _too_ quickly though. If your MVP
isn't necessarily correct at first, you might introduce some technical debt
which come back to bite you as you try to build on it later.

Before iterating and adding more features, make sure you have a small but
reliable foundation. Whichever features you choose to implement early should be
correct, and you should probably have tests to verify the correctness. This will
hopefully make things a lot easier in the long run.
