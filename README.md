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
In 10x speed, I see myself walk in sit down at the planning terminal.

On the little simulated screen, I again see myself walking into the room, starting up the planning terminal, and then almost too small to see, a simulated screen in that simulation.

I realize, now, that the simulation is no longer running in faster than real time, but much slower, under the pressure of running hundreds, thousands of nested simulations.
As curious as I was to see my own future, I lose patience.

I close the whole-room simulation and run the contraption-only simulation, once for each lever.
I pull the left lever and get my juice, the delicious juice that robots crave.

(What juice do robots crave? How about tritiated water to power my betavoltaics.)

## The usual trick of excluding yourself from the simulation

Simulation in real life is like the contraption-only simulation.
But it was not obvious that simulation _had_ to exclude the decider.
Even the great decision theorist LJ Savage missed it, in his book _The Foundations of Statistics_.

In Savage's decision theory, an _act_ is a function that maps a state of the world to a consequence.
For the juice-craving robot, there is only one possible state of the world: the full model of the contraption.
But there are two acts, mapping to juice or no juice.

"World" seems like an inappropriate term for a contraption, in Savage's book, it is defined as "the object of interest".
For example, in the decision problem of what to do with an egg that may or may not be rotten, the world is the egg.
Readers concerned that this may be too narrow a conception of "the world" will find that he goes on to consider: "if the person is interested in the only brown egg in a dozen, should that egg or the whole dozen be taken as the world?"

After proposing the world of a dozen eggs, he does consider that the state of the world may be the "exact and entire past, present, and future history of the universe".
He does not seem to realize the inconsistency with his own definition of an act, which presumes that two different acts can map the same state to two different consequences.
The future history of the universe is compatible with only one consequence.

The juice-craving robot avoided this problem in the usual way, by simulating just the system of interest in their environment.
I'd rather not rely on this.
Ultimately the reason is that I want to play robots against each other in games like [David Lewis's prisoner's dilemma against a replica of yourself](https://www.jstor.org/stable/2265034).
But even when you don't encounter a replica of yourself, you are there in every decision problem, at least in a sufficiently complete model.
We can address all the same issues by asking: how can we decide what lever to pull, using the whole-room simulation?

One idea is that the simulator should model me as a playable avatar.
Then I could try out each lever and see what happens.
But that seems to be just a disguised way of excluding myself from the simulation.
I have extended the boundary of the simulation past the contraption, but only as far as my skin (or casing, since I'm a robot).
My internal mechanisms, my program, is not being simulated.

## How to decide with a deterministic simulation of myself

When I previously posted about a scenario like this, [Tapatakt suggested a modification to the whole-room simulation](https://www.lesswrong.com/posts/xaYyNqg24hagyPKgj/how-to-prove-a-counterfactual-in-space-pizza-court?commentId=aebDTDgWumv2ak4kB).
First it has a much more restricted user interface.
Instead of displaying the simulation as a video, it just gives a final decision: let's say, a number "1" or number "2".

Furthermore, there's one thing left out of the simulation: the planning terminal itself.
The simulated terminal is just an empty box, appearing on the outside like a planning terminal.

Two simulations are run: one where the dummy planning terminal displays the number "1", and one where it displays the number "2".
The run continues until I return to the computer, and type either "good" or "bad".
Once both finish, the real computer displays "1" or "2", depending on which got the "good" feedback.

The extraordinary thing about this kind of simulation is that it fully includes me, the robot, my whole program, deterministically.
Every step of the simulation proceeds lawfully, without any miraculous intervention to force one lever pulled or the other, except for the output of the dummy planning terminal.
