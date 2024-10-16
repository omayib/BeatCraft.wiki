![](https://craftingbeat.com/wp-content/uploads/2024/10/pip-install-beatcraft-2.gif)

# **What is BeatCraft?**
BeatCraft came to life when I noticed my friend, a game programmer, was struggling to find the right sounds for their game. They were busy with game logic, optimization, and visuals, but sound? Not so much.

As an AI Engineer and musician, I found this problem super interesting. That's when i decided to create an SDK that can easily fit into any game programming framework, especially in Python. And thus, BeatCraft was born - crating beautiful beats for your game!

Open [https://craftingbeat.com](https://craftingbeat.com){:target="_blank"} for listening the result.

# **Wanna Try it?**
## Prerequisite
### Soundfont Setup
1. Soundfonts are needed to convert MIDI files to WAV. [Follow this guide](https://member.keymusician.com/Member/FluidR3_GM/index.html) to get started.
2. Install fluidsynth:
* On Ubuntu : `sudo apt-get install fluidsynth` 
* On macOS :  `brew install fluidsynth`
* On Windows : Follow instructions [here](https://github.com/omayib/BeatCraft/wiki/Setup-Fluidsynth-in-Windows)
* On Google Colab : Follow instruction [here](https://github.com/omayib/BeatCraft/wiki/Setup-FluidSynth-in-Google-Colab-Environment)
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

## Set the default output directory
In Linux/MacOS
```
export DEFAULT_OUTPUT_DIR="/path/to/output/directory"
```
Check the environment
```
echo $DEFAULT_OUTPUT_DIR
```



In Windows you can follow this command
```
set DEFAULT_OUTPUT_DIR=C:\path\to\output\directory
```

Check the environment
```
echo %DEFAULT_OUTPUT_DIR%
```

For Google Colab, follow instruction bellow
```
import os

# Set the environment variable
os.environ['DEFAULT_OUTPUT_DIR'] = '/content/output_directory'
```

# **How do we evaluate the algorithm?**
We're all about generating amazing melodies by combining music knowledge with smart algorithms. To keep things on point, we use a mix of musical intuition and objective measurements to evaluate our result. We've got a few method we rely on to do that.


## **1. Syncopation**

Syncopation refers to rhythms that emphasize off-beats or weak beats, creating a sense of surprise or tension in the music.
We analyze the positions of accented beats (e.g., notes that fall on off-beats or weak beats) using a syncopation index or complexity measures like the Gómez-Naveda Syncopation Index.
High syncopation can make a rhythm more "complex" but may sound less "regular" or "predictable." [Read more about it.](https://github.com/omayib/BeatCraft/wiki/G%C3%B3mez%E2%80%90Naveda-Syncopation-Index)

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