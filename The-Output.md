Once complete run the SDK, you have several file in the `output` directory. Its contain report for evaluation in each iteration. There are the structure output file of once iteration.
```
output
|- music-game.mid
|- music-game.wav
|- [date-time]_[genre]-[mood]-[emotional].wav
|- ga_evaluation_[date-time]_**pitch_contour**_[date-time]_[genre]-[mood]-[emotional].json
|- audio_analyze_[date-time]_**pitch_contour**_[date-time]_[genre]-[mood]-[emotional].json
|- audio_analyze_[date-time]_**mel_spectogram**_[date-time]_[genre]-[mood]-[emotional].json
|- audio_analyze_[date-time]_**spectogram**_[date-time]_[genre]-[mood]-[emotional].json
|- audio_analyze_[date-time]_feature-**energy_entropy-vs-spectral_entropy**_[date-time]_[genre]-[mood]-[emotional].json
|- audio_analyze_[date-time]_feature-**spectral_centroid-vs-spectral_spread**_[date-time]_[genre]-[mood]-[emotional].json
|- audio_analyze_[date-time]_feature-**zcr-vs-energy**_[date-time]_[genre]-[mood]-[emotional].json
|- audio_analyze_[date-time]_**features-0**_[date-time]_[genre]-[mood]-[emotional].json
|- feature-**energy_entropy-vs-spectral_entropy**_[date-time]_[genre]-[mood]-[emotional].png
|- feature-**spectral_centroid-vs-spectral_spread**_[date-time]_[genre]-[mood]-[emotional].png
|- feature-**zcr-vs-energy**_[date-time]_[genre]-[mood]-[emotional].png
|- **mel_spectrogram**_generated_music_[date-time]_[genre]-[mood]-[emotional].png
|- **pitch_contour**_generated_music_[date-time]_[genre]-[mood]-[emotional].png
|- **spectrogram**_generated_music_[date-time]_[genre]-[mood]-[emotional].png
|- **waveform**_generated_music_[date-time]_[genre]-[mood]-[emotional].png
|- **pitch_diversity**_evaluation_[date-time]_[genre]-[mood]-[emotional].png
|- **fitness_score**_evaluation_[date-time]_[genre]-[mood]-[emotional].png
|- **features-0**_[date-time]_[genre]-[mood]-[emotional].png
```
example [date-time]_[genre]-[mood]-[emotional].wav -> 0_2024-10-12_14-12-42_GameGenre.RPG-GameMood.RELAXING-GameEmotional.CHALLENGE
features-0 is can be mfcc, chroma, or energy