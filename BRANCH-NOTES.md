# fix/legibility-type-and-button

Type sizes and the lock-screen input, to the 44px floor. The app itself is unchanged: the
lock screen is one input and one button, and everything the product does sits behind it.

## What changed, stated exactly

The lock input was 296x41 at y480.3 with `margin-bottom: 0`. It is now 296x44 at the same
top edge with `margin-bottom: -3px`.

It is NOT pixel-identical. The painted box is 3px taller and its bottom border sits 3px
lower. What is identical is THE LAYOUT BELOW, because the -3px margin absorbs the growth:
the card, the button and everything under it sit exactly where they did.

An earlier note in this lane called the card pixel-identical. That was wrong and a diff
contradicts it; the correct claim is the one above.

## The effective hit region is larger than 44

A tap 1.7px BELOW the input's box still focuses it, so something wraps it - most likely the
label - and the reachable region is bigger than the box measures. 44 is a lower bound on
that control, not its size. Confirmed not to overlap the button below: a tap at y555 lands
on BUTTON#unlock.

So the floor is met on the measured box and exceeded in practice, and the neighbouring
control is not swallowed by the overflow.
