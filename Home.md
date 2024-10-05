# **What is BeatCraft?**
BeatCraft came to life when I noticed my friend, a game programmer, was struggling to find the right sounds for their game. They were busy with game logic, optimization, and visuals, but sound? Not so much.

As an AI Engineer and musician, I found this problem super interesting. That's when i decided to create an SDK that can easily fit into any game programming framework, especially in Python. And thus, BeatCraft was born - crating beautiful beats for your game!

# **Wanna Try it?**
## Prerequisite
### Soundfont Setup
1. Soundfonts are needed to convert MIDI files to WAV. [Follow this guide](https://member.keymusician.com/Member/FluidR3_GM/index.html) to get started.
2. Install fluidsynth:
* On Ubuntu : `sudo apt-get install fluidsynth` 
* On macOS :  `brew install fluidsynth`
3. Set the soundfont path in your project directory with this command  
```
export SOUND_FONT_PATH=$PATH:/path/to/fluidsynth
```
4. In the SDK, the path will be used like this: 
```
self.sound_font = sound_font or os.getenv('SOUND_FONT_PATH')
```
The command `export SOUND_FONT_PATH=$PATH:/path/to/fluidsynth` sets the environment variable SOUND_FONT_PATH temporarily for the current terminal session. Once you close the terminal or start a new session, the environment variable will no longer be set.

Making the SOUND_FONT_PATH permanent
To make the environment variable permanent across sessions, you need to add it to your shell's configuration file. This will ensure that the variable is set every time you open a new terminal session.  Follow this step to make the variable permanent.
Add the export command to your ~/.bashrc (linux) or ~/.bash_profile (macOS) file:
```
echo 'export SOUND_FONT_PATH="/path/to/soundfont.sf2"' >> ~/.bashrc
```
for macOS:
```
echo 'export SOUND_FONT_PATH="/path/to/soundfont.sf2"' >> ~/.bash_profile
```
After adding the line, reload the file to apply the changes.
```
source ~/.bashrc  # For Linux
source ~/.bash_profile  # For macOS
```



How do we evaluate the algorithm?
We're all about generating amazing melodies by combining music knowledge with smart algorithms. To keep things on point, we use a mix of musical intuition and objective measurements to evaluate our result. We've got a few method we rely on to do that.



## **1. Syncopation**

Syncopation refers to rhythms that emphasize off-beats or weak beats, creating a sense of surprise or tension in the music.
We analyze the positions of accented beats (e.g., notes that fall on off-beats or weak beats) using a syncopation index or complexity measures like the Gómez-Naveda Syncopation Index.
High syncopation can make a rhythm more "complex" but may sound less "regular" or "predictable."

The **Gómez-Naveda Syncopation Index** is designed to measure the level of syncopation in a rhythm by quantifying how much the rhythm deviates from the expected strong beats in a metric hierarchy. While Gómez and Naveda did not publicly release a simple mathematical formula that can be directly cited, their approach generally follows principles found in syncopation measures across rhythmic analysis, based on **metric hierarchy** and the **shift in accents** from strong beats to weak beats.

### General Idea:
- **Metric Hierarchy**: Each position in the measure (e.g., beats 1, 2, 3, 4 in 4/4 time) has a different level of "strength." The most important beats are given higher weights (stronger metric positions), while off-beats or subdivisions (like 1.5, 2.5, etc.) are given lower weights.
- **Syncopation Measure**: Syncopation arises when notes or accents are placed on weaker beats (lower-weighted positions) instead of the expected strong beats.

### **Steps of the Syncopation Index Calculation**:

1. **Assign Metric Weights**: 
   - Each beat in the measure is assigned a weight based on its position within the metric. For example, in 4/4 time:
     - Beat 1 (downbeat) is the strongest and might have a weight of 4.
     - Beat 3 (midway) is also strong, but less than beat 1, so it could have a weight of 3.
     - Beats 2 and 4 are weak and might have a weight of 1.
     - Off-beats (like 0.5, 1.5, 2.5, 3.5) could have weights of 0, as they are typically the weakest.

2. **Find the Next Strong Beat**:
   - For each note in the rhythmic pattern, identify the **next strong beat**. This is the next beat that has a high metric weight (like beats 1 or 3).
   - Syncopation occurs when a note falls on a weak beat (low metric weight) and is followed by silence or a weaker beat before the next strong beat arrives.

3. **Syncopation Score Calculation**:
   - For each note, calculate the difference between the **current beat's weight** (where the note falls) and the **next strong beat's weight**.
   - The larger the difference, the higher the syncopation score for that note.

4. **Summing Syncopation Contributions**:
   - The total syncopation score is the sum of these differences for all notes in the rhythm. This provides a measure of how much the rhythm deviates from a regular, expected pattern.

### **Mathematical Formula (Simplified)**:
The syncopation index can be represented by the following formula:

\[
S = \sum_{i=1}^{N} \left| W_{\text{next\_strong\_beat}(i)} - W_{\text{current\_beat}(i)} \right|
\]

Where:
- \( S \) is the syncopation index (overall syncopation score).
- \( N \) is the total number of notes in the rhythm.
- \( W_{\text{current\_beat}(i)} \) is the weight of the beat where the \( i \)-th note occurs.
- \( W_{\text{next\_strong\_beat}(i)} \) is the weight of the **next strong beat** after the \( i \)-th note.
- The **absolute difference** between the two weights indicates the degree of syncopation contributed by the \( i \)-th note.

### Example of Metric Weights in 4/4 Time:

| Beat | Metric Weight |
|------|---------------|
| 0    | 4 (strongest) |
| 0.5  | 0 (off-beat)  |
| 1    | 1 (weak beat) |
| 1.5  | 0 (off-beat)  |
| 2    | 3 (strong beat)|
| 2.5  | 0 (off-beat)  |
| 3    | 1 (weak beat) |
| 3.5  | 0 (off-beat)  |

### Example Calculation:

Let’s consider a simple rhythmic pattern: `[(0, 1), (1.5, 0.5), (2, 1), (3.5, 0.5)]`.

For each note:
1. **Note at beat 0** (weight 4):
   - Next strong beat: 2 (weight 3).
   - Syncopation contribution: \( |4 - 3| = 1 \).

2. **Note at beat 1.5** (weight 0):
   - Next strong beat: 2 (weight 3).
   - Syncopation contribution: \( |0 - 3| = 3 \).

3. **Note at beat 2** (weight 3):
   - Next strong beat: 4 (which is the start of the next measure, weight 4).
   - Syncopation contribution: \( |3 - 4| = 1 \).

4. **Note at beat 3.5** (weight 0):
   - Next strong beat: 4 (which is the start of the next measure, weight 4).
   - Syncopation contribution: \( |0 - 4| = 4 \).

Total Syncopation Index: \( 1 + 3 + 1 + 4 = 9 \).

### Conclusion:
The **Gómez-Naveda Syncopation Index** captures the deviation of rhythms from expected metric positions by comparing the metric strength of the current beat to the next strong beat. The more a rhythm emphasizes off-beats or weak beats before a strong beat arrives, the higher the syncopation score.

This formula and method are useful for analyzing syncopation in various musical genres, especially in rhythms where syncopation is a key feature (e.g., jazz, African music, Latin music). The index is an important tool for quantifying rhythmic complexity in music analysis.

Let me know if you need further clarification or more detailed examples!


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