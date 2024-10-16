![](https://craftingbeat.com/wp-content/uploads/2024/10/pip-install-beatcraft-2.gif)

# **What is BeatCraft?**
BeatCraft came to life when I noticed my friend, a game programmer, was struggling to find the right sounds for their game. They were busy with game logic, optimization, and visuals, but sound? Not so much.

As an AI Engineer and musician, I found this problem super interesting. That's when i decided to create an SDK that can easily fit into any game programming framework, especially in Python. And thus, BeatCraft was born - crating beautiful beats for your game!

Open [https://craftingbeat.com](https://craftingbeat.com) for listening the result.

# **Wanna Try it?**
## Prerequisite
### Environment
We recommend the minimum spec for generate music is 16 GB ram. If you are using Google Colab free version, you only have 12 GB RAM and the process will automatically stopped when reach tha maksimum ram usage.
### Soundfont Setup
1. Soundfonts are needed to convert MIDI files to WAV. [Follow this guide](https://member.keymusician.com/Member/FluidR3_GM/index.html) to get started.
2. Install fluidsynth:
* On Ubuntu : `sudo apt-get install fluidsynth` 
* On macOS :  `brew install fluidsynth`
* On Windows : follow instructions [here](https://github.com/omayib/BeatCraft/wiki/Setup-Fluidsynth-in-Windows)
* On Google Colab : follow instruction [here](https://github.com/omayib/BeatCraft/wiki/Setup-FluidSynth-in-Google-Colab-Environment)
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
Add the export command to your `~/.bashrc` (linux) or `~/.bash_profile` (macOS) file:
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
### Installation
BeatCraft is available on PyPI. To install it, run:
```bash
pip install beatcraft
```

If you encounter conflicts, refer to the dependencies we utilize here.

It's advisable to run your pip command with constraints to avoid potential dependency conflicts:
```bash
pip install beatcraft -c constraints.txt
```

here is the `constrains.txt` file:
```
pandas==2.2.3
numpy>=1.26.0
matplotlib==3.9.2
gradio==4.44.0
torchmetrics==1.4.2
encodec==0.1.1
```

## Usage
To use BeatCraft in your Python code, start by importing it:

```python
from beat_craft_sdk.core import BeatCraft

sdk = BeatCraft()
```

### Define the parameter
You can define parameters using `BeatCraftConfig`:
```python
bcconfig = BeatCraftConfig(file_name='output_bt')
```

Initialize `BeatCraft` with your configuration

```python
sdk = BeatCraft(bcconfig)
melodies = sdk.compose_melody()
print(f"{melodies}")
```

The result will be a list of paired notes and their durations (note values):
```python
[(1, 65), (1, 67), (0.5, 64), (0.25, 67), (0.25, 62), (2, 62), (0.25, 65), (1, 62), (2, 59), (0.5, 65), (4, 67), (1, 62), (0.25, 0), (0.25, 67), (1, 60), (0.5, 0), (0.25, 67)]
```
By default, the algorithm uses a Genetic Algorithm. However, you can change the melody generation algorithm:

```python
sdk = BeatCraft(output_dir='output',file_name='music-game')
sdk.set_melody_engine(CraftingBackingTrack())
melodies = sdk.compose_melody()
```
### Play the Generated MIDI Melody
Would you like to listen to the generated MIDI melody? Here’s how:
```python
sdk.play_generated_music('output/music-game.mid')
```

Now that you have a beautiful melody. It's time to generate the full music
```python
# Convert the midi file into wav
conv = AudioConverter('output/music-game.mid','output/music-game.wav')
conv.midi_to_wav()

# lets make the music
sdk.generate_rythm('output/output_bt.wav','output')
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