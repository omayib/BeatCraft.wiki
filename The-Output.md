Once complete run the SDK, you have several file in the `output` directory. Its contain report for evaluation in each iteration. There are the structure output file of once iteration.
```
output
|- music-game.mid
|- music-game.wav
|- [date-time]_[genre]-[mood]-[emotional].wav
|- ga_evaluation_[date-time]_pitch_contour_[date-time]_[genre]-[mood]-[emotional].json
|- audio_analyze_[date-time]_pitch_contour_[date-time]_[genre]-[mood]-[emotional].json
|- audio_analyze_[date-time]_mel_spectogram_[date-time]_[genre]-[mood]-[emotional].json
|- audio_analyze_[date-time]_spectogram_[date-time]_[genre]-[mood]-[emotional].json
|- audio_analyze_[date-time]_feature-energy_entropy-vs-spectral_entropy_[date-time]_[genre]-[mood]-[emotional].json
|- audio_analyze_[date-time]_feature-spectral_centroid-vs-spectral_spread_[date-time]_[genre]-[mood]-[emotional].json
|- audio_analyze_[date-time]_feature-zcr-vs-energy_[date-time]_[genre]-[mood]-[emotional].json
|- audio_analyze_[date-time]_features-0_[date-time]_[genre]-[mood]-[emotional].json
|- feature-energy_entropy-vs-spectral_entropy_[date-time]_[genre]-[mood]-[emotional].png
|- feature-spectral_centroid-vs-spectral_spread_[date-time]_[genre]-[mood]-[emotional].png
|- feature-zcr-vs-energy_[date-time]_[genre]-[mood]-[emotional].png
|- mel_spectrogram_generated_music_[date-time]_[genre]-[mood]-[emotional].png
|- pitch_contour_generated_music_[date-time]_[genre]-[mood]-[emotional].png
|- spectrogram_generated_music_[date-time]_[genre]-[mood]-[emotional].png
|- waveform_generated_music_[date-time]_[genre]-[mood]-[emotional].png
|- pitch_diversity_evaluation_[date-time]_[genre]-[mood]-[emotional].png
|- fitness_score_evaluation_[date-time]_[genre]-[mood]-[emotional].png
|- features-0_[date-time]_[genre]-[mood]-[emotional].png
```
**example** 
* `[date-time]_[genre]-[mood]-[emotional].wav` -> `0_2024-10-12_14-12-42_GameGenre.RPG-GameMood.RELAXING-GameEmotional.CHALLENGE.wav`
* features-0 is can be mfcc, chroma, or energy