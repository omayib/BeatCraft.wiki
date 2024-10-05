Welcome to the BeatCraft wiki!

# **What is BeatCraft?**
BeatCraft came to life when I noticed my friend, a game programmer, was struggling to find the right sounds for their game. They were busy with game logic, optimization, and visuals, but sound? Not so much.

As an AI Engineer and musician, I found this problem super interesting. That's when i decided to create an SDK that can easily fit into any game programming framework, especially in Python. And thus, BeatCraft was born - crating beautiful beats for your game!

How do we evaluate the algorithm?
We're all about generating amazing melodies by combining music knowledge with smart algorithms. To keep things on point, we use a mix of musical intuition and objective measurements to evaluate our result. We've got a few method we rely on to do that.

## **1. Syncopation**

Syncopation refers to rhythms that emphasize off-beats or weak beats, creating a sense of surprise or tension in the music.
We analyze the positions of accented beats (e.g., notes that fall on off-beats or weak beats) using a syncopation index or complexity measures like the Gómez-Naveda Syncopation Index.
High syncopation can make a rhythm more "complex" but may sound less "regular" or "predictable."


## **2. Rhythmic Density**
Rhythmic density refers to how many notes are played within a given time frame.
Patterns with higher density have more notes and may sound more energetic, while lower-density patterns may sound more relaxed.
Measurement:

Count the number of notes per bar (or per beat). Rhythms with higher density will have more notes, while lower density will have fewer.
You can calculate the average inter-onset interval (IOI) between notes to determine how dense the rhythm is. Shorter IOIs correspond to higher density.

## **3. Evenness and Symmetry**
A well-balanced rhythm often distributes note events in a way that feels even and symmetric over time.
A rhythm that is too uneven might feel disjointed, while one that is too even might sound monotonous.
Measurement:

Rhythmic evenness can be measured using statistical measures such as variance or the standard deviation of inter-onset intervals (the time between consecutive note events). Lower variance often indicates more evenly spaced notes.
Tools like the Loomis Measure of Rhythmic Evenness assess the evenness of note distribution