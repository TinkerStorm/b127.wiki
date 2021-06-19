## Theoretical Data Model

```prisma
model Entry {
  id Int @id @default(autoincrement())
  key String @unique
  variations String[] // by levenshtein distance threshold lower than 0.4
  related Entry[] @relation(references: [id])
  // flags EntryFlag
}

enum EntryFlag {
  INITIATOR
  REGULAR
  CONNECTOR
  TERMINATOR
}

// Partial
model Sentences {
  id Int @id @default(autoincrement())
}
```

**TODO:** Rewrite for SQL / MariaDB schema use

## `fast-levenshtein` Distance Ratio (`f(a, b) / (#a + #b)`)

Determine the percentage of characters changed based on the calculated levenshtein distance and the length of the strings combined.

```js
var fastLevenshtein = require("fast-levenshtein")

var list = [
  ["add", "added"], // 0.250
  ["add", "adding"],// 0.333
  ["add", "remove"] // 0.667
]

list.map(([a, b]) => `${a} ~ ${b} = ${
  (fastLevenshtein.get(a, b) / (a.length + b.length)).toFixed(3)
}`).join("\n")
```

## Group / Filter / Sort

The existence of different categories and operations implies they can be compounded together.

- [ ] Group by...
  - [ ] Continuity
  - [ ] Film
    - [ ] Scene
  - [ ] Book
    - [ ] Chapter
  - [ ] Show
    - [ ] Episode
    - [ ] Season
  - [ ] Year
  - [ ] Speaker
- [ ] Filter by...
  - [ ] Film
  - [ ] Show (Episode, Season, Continuity)
  - [ ] Universe
  - [ ] Year
  - [ ] Speaker
- [ ] Sort by...
  - [ ] Speaker
  - [ ] ~~Line position~~ - irrelevent

## Additional factors

- Consideration for phrase weight (allowing a neural net to learn the weight of different word relations)
- Use of syllables instead of words
- Allow use of punctuation and symbols
  - A sentence should end only if there is a space after a full stop (typically).
  - How should a sentence terminator be handled in the middle of a quote / speech line? - specifically referring to literature
- Consider use of `.toml` as an alternative data store method. Very much native to that of what was planned with `.markov`.
- Consider possibility for another library to take a result from `markov-storm` and compile it into a video clip based on the words and context provided (intended origin, character*s* to say this line, etc.)
- Consider possibility to allow for the data to be exported to a file or a database.