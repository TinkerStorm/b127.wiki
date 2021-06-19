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