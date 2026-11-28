# Making decisions with a simulation that includes yourself

I enter a room.

On a high shelf is a bottle of delicious juice, sitting just on the edge but out of reach.

There is also a Rube Goldberg mechanism, ending in two rods.
One will knock the juice over the edge and down to my level.
The other will knock it to the back of the shelf, forever inacesssible.

There are also two levers.
Although all the machinery is in plain sight, it is not at all clear which lever will activate which rod.

Thankfully, there is also a "planning terminal", an extremely powerful simulation computer.
The terminal stores a complete snapshot of the room, taken the moment I closed the door behind me.

The terminal has a program that simulates the contraption, with either of the two levers pulled.
Although I want the juice, I leave that aside for the moment, tempted by another progam, which simulates the entire room, including me.

I am, in fact, as perfectly predictable as the machine.
I am a machine, a robot, and the simulation knows not only my hardware but my program.

I run the whole-room simulation, eager to see how my choice goes.
If I see myself pulling the lever and getting juice, I can then just pull that lever in real life.
And if not, I figured, I could just do the opposite of what I did in the simulation.
That seems impossible because the simulation is perfect, but for robot juice, what could stop me?

Running it looks just like watching a security camera recording.
I see myself walk in and look around, and realizing this will never go anywhere, I speed up the simulation.
I see myself sitting down at the planning terminal and running this very program.
On the little simulated screen, I see myself walking into the room, sitting down at the terminal.
And almost too small to see, a simulated screen in the simulation, showing myself walking in.

I realize, now, that the simulation is no longer running in faster than real time, but much slower, under the pressure of running hundreds, thousands of nested simulations.
As curious as I was to see my own future, I lose patience.

I close the whole-room simulation and run the contraption-only simulation, once for each lever.
I pull the left lever and get my juice, the delicious juice that robots crave.

(What juice do robots crave? How about tritiated water to power my betavoltaics.)

## The usual trick of excluding yourself from the simulation

People make decisions with simulations like the contraption simulation.
I used to simulate each of a list of candidate molecules, to pitch the most promising to our organic chemist collaborator to synthesize.
These simulations were of just the atoms in the molecule, not of the surrounding world including the chemist and the measuring instrument.

As we saw in the juice scenario, decision by simulation hit an infinite loop.
Not because the room is impossible to simulate.
Someone outside the room could simulate it without issue.
Only because the simulation must invoke itself.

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
