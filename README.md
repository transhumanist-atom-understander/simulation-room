Decision theory without uncertainty is so stupid simple there's nothing to say about it, right?
There's a list of options, each maps to a consequence, you pick the consequence you like best.

That seems to have been the attitude before Newcomb's problem.
But I think the issues Newcomb's problem raised were always there, as we can see if we take a computational perspective on even the simplest decision problems.

## Pulling a lever for juice reward

I enter a room.
On a high shelf is a bottle of delicious juice, sitting just on the edge but out of reach.

There is also a Rube Goldberg mechanism, which will either knock the juice to the back of the shelf, or down to my level, depending on which of two hammers swings.

There are also two levers, which set the contraption in motion in different ways.
Although the machinery is in plain sight, I cannot tell which lever will swing which hammer.

Thankfully, there is also a planning terminal, an extremely powerful simulation computer.
The terminal has a program that simulates the contraption.

But I am tempted by its second program, which simulates the entire room, including me.
It works because I am a robot, as perfectly predictable as the contraption.

I run the whole-room simulation, eager to see how my choice goes.
If I see myself pulling a lever and getting juice, then I know what to do.

And if not, I figure, I could just do the opposite of what I did in the simulation.
That seems impossible, but for robot juice, what could stop me?

Running it looks just like watching a security camera recording, but sped up 10x.
I see myself walk in and sit down at the planning terminal, and watch the little simulated screen.

On that screen, I again see myself walk into the room and sit at the terminal.
And then almost too small to see, a simulated screen in that simulation.

This continues with thousands of nested simulations, but now much slower than real time.
As curious as I was to see my own future, I lose patience.

I close the whole-room simulation and run the contraption-only simulation, once for each lever.
I pull the left lever and get my juice, the delicious juice that robots crave.

(What juice do robots crave? How about tritiated water to power my betavoltaics.)

## What's wrong with excluding yourself from the simulation?

Simulation in real life has a narrow scope, like the contraption-only simulation.
This works, and the juice-craving robot has no complaint.

But why couldn't we use the whole-room simulation?
Do we really have to narrow the scope, even with an arbitrarily powerful computer?

It's important to handle nested simulations for game theory—that is, player-vs-player.
For example, there's the classic problem of two robots in a prisoner's dilemma.

But the same issue is already there in the player-vs-environment example above.
To me it's unsatisfying to rely on a narrow simulation to paper over the recursion.

So let's not be satisfied with the contraption-only simulation.
What kind of whole-room simulation could have been used to make the decision?

## How to decide with a deterministic simulation of myself

One idea is for the simulation to work like a videogame, with a playable avatar.
This extends the boundary of the simulation past the contraption, but only as far as my skin.

There's [a solution I like better](https://www.lesswrong.com/posts/xaYyNqg24hagyPKgj/how-to-prove-a-counterfactual-in-space-pizza-court?commentId=aebDTDgWumv2ak4kB), because it simulates me as a mechanism.
First of all, the planning terminal no longer gives video, just displays "Left" or "Right".
When I see its answer, I pull the corresponding lever on the contraption, and then type into the terminal either "juice" or "no juice".

To get the answer, the terminal does two whole-room simulations.
In these simulations, it replaces itself with a dummy, displaying "Left" in one simulation and "Right" in the other.
Once both of my simulated selves type in their answers, the terminal (the real one) displays whatever led to juice.

To me that's a fully satisfying solution for a single-player game.
But in the single-player game we could have avoided the issue, so what about game theory?
Then you're not simulating yourself, but an adversary, [and have to deal with them trying to probe whether it's a dummy terminal](https://www.lesswrong.com/posts/5X8bXKaPNiZsNw2FG/a-failed-solution-to-open-source-game-theory-1).
But a provability analogue seems to work: "[what would my opponent do if they had a proof of my cooperation?](https://www.lesswrong.com/posts/KRyuwyQiaDPdaHnuk/inside-the-mind-of-a-fair-player-cooperating)"
(By the way, I recently posted [an explanation of why that's equivalent to the more usual FairBot](https://www.lesswrong.com/posts/A6vtipePkrQuuebKF/from-fairbot-to-other-cooperation-conditions-by-substitution)).
