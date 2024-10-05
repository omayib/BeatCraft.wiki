# Gómez-Naveda Syncopation Index

The **Gómez-Naveda Syncopation Index** is designed to measure the level of syncopation in a rhythm by quantifying how much the rhythm deviates from the expected strong beats in a metric hierarchy. While the exact formula used by Gómez and Naveda is not publicly available, their approach generally follows well-known principles of syncopation measures based on **metric hierarchy** and the **shift in accents** from strong beats to weak beats.

## General Idea

- **Metric Hierarchy**: Each position in the measure (e.g., beats 1, 2, 3, 4 in 4/4 time) has a different level of "strength." The most important beats are given higher weights (stronger metric positions), while off-beats or subdivisions (like 1.5, 2.5, etc.) are given lower weights.
- **Syncopation Measure**: Syncopation occurs when notes or accents are placed on weaker beats (lower-weighted positions) instead of the expected strong beats.

## Steps of the Syncopation Index Calculation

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

## Mathematical Formula (Simplified)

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

## Example of Metric Weights in 4/4 Time

| Beat  | Metric Weight   |
|-------|-----------------|
| 0     | 4 (strongest)    |
| 0.5   | 0 (off-beat)     |
| 1     | 1 (weak beat)    |
| 1.5   | 0 (off-beat)     |
| 2     | 3 (strong beat)  |
| 2.5   | 0 (off-beat)     |
| 3     | 1 (weak beat)    |
| 3.5   | 0 (off-beat)     |

## Example Calculation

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

## Conclusion

The **Gómez-Naveda Syncopation Index** captures the deviation of rhythms from expected metric positions by comparing the metric strength of the current beat to the next strong beat. The more a rhythm emphasizes off-beats or weak beats before a strong beat arrives, the higher the syncopation score.

This formula and method are useful for analyzing syncopation in various musical genres, especially in rhythms where syncopation is a key feature (e.g., jazz, African music, Latin music). The index is an important tool for quantifying rhythmic complexity in music analysis.