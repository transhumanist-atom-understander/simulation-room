# Making decisions with a simulation that includes yourself

I enter a room.
On a high shelf is a bottle of delicious juice, sitting just on the edge but out of reach.

There is also a Rube Goldberg mechanism, which will either knock the juice to the back of the shelf, or down to my level, depending on which of two hammers swings.

There are also two levers.
The machinery is in plain sight, but I cannot tell which lever will swing which hammer.

Thankfully, there is also a planning terminal, an extremely powerful simulation computer.
The terminal has a program that simulates the contraption.

But I am tempted by its second program, which simulates the entire room, including me.
It works because I am a robot, as perfectly predictable as the contraption.

I run the whole-room simulation, eager to see how my choice goes.
If I see myself pulling a lever and getting juice, then I know what to do.

And if not, I figured, I could just do the opposite of what I did in the simulation.
That seems impossible, but for robot juice, what could stop me?

Running it looks just like watching a security camera recording.
In 10x speed, I see myself walk in and sit down at the planning terminal.

On the little simulated screen, I again see myself walking into the room, starting up the planning terminal, and then almost too small to see, a simulated screen in that simulation.

I realize, now, that the simulation is no longer running in faster than real time, but much slower, under the pressure of running hundreds, thousands of nested simulations.
As curious as I was to see my own future, I lose patience.

I close the whole-room simulation and run the contraption-only simulation, once for each lever.
I pull the left lever and get my juice, the delicious juice that robots crave.

(What juice do robots crave? How about tritiated water to power my betavoltaics.)

## What's wrong with excluding yourself from the simulation?

Simulation in real life has a narrow scope, like the contraption-only simulation.
As the robot in the simulation, I have my juice and have no complaint.

But as the writer, I want to know, why couldn't we use whole-room simulation?
Even with an arbitrarily powerful computer, do we really have to narrow the scope?

Ultimately the reason I want to handle nested simulations is for game theory.
One classic problem is a robot playing a prisoner's dilemma against another identical robot.

But we can address all the same issues in a single-player game.
So let's not be satisfied with the contraption-only simulation, and ask: what kind of whole-room simulation could have been used to make the decision?

## How to decide with a deterministic simulation of myself

One idea is for the simulation to work like a videogame, with a playable avatar.
This extends the boundary of the simulation past the contraption, but only as far as my skin.


There's [a solution I like better](https://www.lesswrong.com/posts/xaYyNqg24hagyPKgj/how-to-prove-a-counterfactual-in-space-pizza-court?commentId=aebDTDgWumv2ak4kB) which simulates me as a mechanism.
First of all, planning terminal no longer gives video, just displays "Left" or "Right".
When I see its answer, I pull the corresponding lever, and then type into the computer either "juice" or "no juice".

The terminal does a whole room simulation, except for the terminal itself, which is replaced with a dummy.
Actually it does two simulations, one with the dummy terminal displaying "Left", the other with it displaying "Right".
The simulations continue until it gets the answers from my simulated self, then it displays whatever led to juice.
