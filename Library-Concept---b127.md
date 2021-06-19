Using the parsing theory from markov-storm / sapphire-framework arguments to form sentences from segments of 'clip(s)'.

A clip would refer to a segment in which a word or phrase is said. A dataset could be created for a movie or episode of a tv show to allow the parser to pick the words out. `markov-storm` is linked by how it creates new sentences based on the existing phrase mapping it is either given or creates for itself.

```ts
interface Phrase {
  key: string
  flags: BitField<PhraseFlag>
  linksTo: Phrase[]
  segments: Segment[]
}

interface BitField<T> {
  // ...
}

enum PhraseFlag {
  noun,
  verb,
  
  begin,
  end
  // etc...
}

interface Segment {
  // timestamp references are to be in ms as bigint
  // while the date structure has useful utilities, it's fixed start does not help with this
  start: bigint
  finish: bigint
  phrase: string
  file: string // from specific file? or is that included at the top of the program (i.e. only allowing one video file to be parsed / used at a time)
}
```