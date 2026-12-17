# Rhyme Lab / Rhyme Book: to-do

Ideas saved for later. Nothing here is built yet.

- **Two-word combinations from linked words.** Link words like "we" + "shall" and let the AI create
  two-word combinations that rhyme (for example "we shall" for evil, "lemon" + "tea" for remedy).
  Related: the phrase builder idea in Rhyme Lab (words that rhyme with the first part of a word, plus
  words that rhyme with the rest).
  - Rule agreed: a combo matches when its words carry the target's VOWEL pattern, consonants don't
    matter. Example target gravy = EI . I: save me, stay free, pain street, pray theme.
  - Built from words already in Rhyme Book (your own vocabulary only).
  - Options: (1) combo builder in the app, sound only, instant; (2) plus an AI "makes sense" filter
    that keeps natural, singable combos and never adds words; (3) meanwhile, ask in a Claude Code chat
    ("make combos for gravy from my book") to find out what works before building 1 and 2.
- **Chat inside Rhyme Book.** After "Sort with AI", a chat box where Claude asks about unclear words and
  the preview updates as you answer (option 3 from the workflow discussion).
- **"Your ear" score in Rhyme Lab.** Count your answers per kind of rhyme so suggestions you usually
  accept come first.
- **Correcting syllable counts and sounds** for words the dictionary gets wrong (for example Monday).
- **Names list download** to remove names automatically from Rhyme Lab's word list.
- **Show syllable-count differences, in both directions.** Example: pain (1 syllable) and meditate
  (3 syllables, ends in "-tate").
  - From **pain's** side: meditate rhymes on all of pain's syllables (a full match for pain), but the
    word itself is longer (+2 syllables), so it is harder to fit into a line.
  - From **meditate's** side: pain matches only 1 of meditate's 3 syllables, so it is a weaker
    ("lower score") rhyme, even if the category is Twin.
  - Today: Rhyme Lab groups by "N of M syllables matched" (the searched word's side) and has a
    "Shortest first" sort; Rhyme Book groups lines by the shown word's own syllables (1s, 2s, 3s).
    Neither shows both numbers together.
  - To decide: how to show both at once (for example "matches 1 of 1 · word has 3"), whether a
    one-sided match should lower the category or only the ordering, and whether it applies the same
    way in Rhyme Lab and Rhyme Book.
