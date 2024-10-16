!sudo apt-get install fluidsynth

# Install Python wrapper for FluidSynth
!pip install midi2audio

# Download and extract SoundFont (GeneralUser GS)
!wget https://schristiancollins.com/generaluser/GeneralUser_GS_1.471.zip
!unzip GeneralUser_GS_1.471.zip -d /content/soundfonts/


# Set paths for SoundFont and the uploaded MIDI file
sound_font_path = "/content/soundfonts/GeneralUser GS 1.471/GeneralUser GS v1.471.sf2"
