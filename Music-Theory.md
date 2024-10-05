# How do we create a melody?
So, when you're making melodies on the guitar, a **phrase** is like a musical sentence. It's a small, cohesive idea that makes sense on its own. Think of it like a line in a song, but with your instrument. Usually, it lasts a few bars (measures), and it wraps up with a sense of completion, often with something called a **cadence**—kind of like a period at the end of a sentence.

Phrases are the building blocks of a melody. If you're jamming on the guitar, a longer solo or riff can be broken down into several smaller phrases strung together. Most of the time, they last about four bars, but depending on what you're playing, they can be longer or shorter.

Here are a few things to keep in mind about musical phrases:
- They deliver a clear musical idea or theme.
- They usually lead to a **cadence**, which gives you that feeling of a pause or rest.
- Phrases can repeat, change up, or evolve as the music flows.

When I'm writing music, I see phrases as a way to guide the listener, whether in a song or an instrumental. And the key to a good phrase? Understanding **note values**—basically, how long you hold or play a note. Each note has its own duration:

- **Whole note** (semibreve) (𝅝  ) is the longest.
- **Half note** (minim) (𝅗𝅥  ) is half the length of a whole note.
- **Quarter note** (crotchet) (𝅘𝅥  ) is half the length of a half note.
- **Eighth note** (quaver) (𝅘𝅥𝅮  ) is half the length of a quarter note.
- **Sixteenth note** (semiquaver) (𝅘𝅥𝅯  ) is half the length of an eighth note.

These note values give your music rhythm and timing, telling you how long to hold each note. For example, if I play a group of notes like **[0.25, 0.25, 0.25, 0.25, 0.25, 0.5, 0.25, 2]**, that’s a rhythmic pattern. Here's what it breaks down to:

- **0.25** is a sixteenth note (semiquaver) (𝅘𝅥𝅯  ),
- **0.5** is an eighth note (quaver) (𝅘𝅥𝅮  ),
- **2** is a half note (minim) (𝅗𝅥  ).

When you string these note values together, you’re shaping a rhythm, which can be the backbone of a guitar riff or melody. If you repeat or arrange these values in a meaningful way, it could even become a **motif** or a **phrase**, depending on what you’re aiming for in the piece.

# From imagination into state of the rule
To create a combination of note durations that meet the following criteria:

1. Time Signature Rule (1 Bar):
> The total sum of note durations must equal 4 (representing 1 bar in a 4/4 time signature).
2. Maximum Sum Rule:
> The sum of all note durations in the combination must not exceed 4. It should be exactly 4 to fulfill the bar's total duration.
3. Maximum Item Rule:
> The combination can contain a maximum of 16 note-duration items. Each item corresponds to one note duration from the list of allowed durations.

Let's explore different ways to create valid combinations of note durations. Here are some examples of combinations:

Allowed Note Durations:
* Whole note (4 beats)
* Half note (2 beats)
* Quarter note (1 beat)
* Eighth note (0.5 beats)
* Sixteenth note (0.25 beats)

Valid Combinations Must Follow:
* The sum of selected note durations = 4.
* The number of note-duration items ≤ 16.

For example:
* One whole note (4 beats) is valid.
* Four quarter notes (1 beat each) are valid.
* Sixteen sixteenth notes (0.25 beats each) are valid.

### Mathematical Representation:

Let:

- 𝑥₁ be the number of whole notes (4 beats each),
- 𝑥₂ be the number of half notes (2 beats each),
- 𝑥₃ be the number of quarter notes (1 beat each),
- 𝑥₄ be the number of eighth notes (0.5 beats each),
- 𝑥₅ be the number of sixteenth notes (0.25 beats each).

#### Objective:

We need to find combinations of 𝑥₁, 𝑥₂, 𝑥₃, 𝑥₄, 𝑥₅ such that they satisfy the following constraints:

#### 1. Total sum of beats (1 bar in 4/4 time):
```math
4x₁ + 2x₂ + x₃ + 0.5x₄ + 0.25x₅ = 4
```

#### 2. Maximum number of items:
```math
x₁ + x₂ + x₃ + x₄ + x₅ \leq 16
```

#### Constraints:
```math
x₁, x₂, x₃, x₄, x₅ \geq 0
```
(non-negative integers, since the number of notes cannot be negative).

```math
x₁ + x₂ + x₃ + x₄ + x₅
```
must be an integer representing the total number of note durations.

### Solution Space:

The solutions to these two equations will give the valid combinations of note durations that satisfy both the duration (1 bar) and item limit constraints.

#### For example:

1. If 𝑥₁ = 1 (one whole note), the rest must be zero:
```math
x₂ = 0, x₃ = 0, x₄ = 0, x₅ = 0
```

2. If 𝑥₁ = 0 and 𝑥₂ = 2 (two half notes), the rest must be zero:
```math
x₃ = 0, x₄ = 0, x₅ = 0
```

This formula allows you to generate all possible combinations of note durations that satisfy the criteria.
