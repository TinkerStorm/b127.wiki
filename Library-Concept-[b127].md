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

## Research into `ffmpeg`

[Demo Word Mapping (partial) - Google Sheets](https://docs.google.com/spreadsheets/d/1wbxDCx6Lfsk5zZeSEq7xll81peV3G7IYD1wzD9pSMjQ/edit#gid=0)

The use of `-i <file>`, `-ss <start>`, `-to <end>` and `<output>` as arguments are to be in the order as given. The timestamp format used by [journey](https://github.com/sudojunior/journey) is *almost what is needed*.

Time taken to slice each clip increases exponentially with start and end timestamps. The merging of files however is a little more complex, the need to use a file list in itself requires the program to be able to name files with specific timestamps and the neccessary terms to be called upon at a later date. These clips should also be cached (but only locally).

Generated files could follow the format of `./{slug(entryPath)}/{slug(from)}_{slug(until)}.mp4`, being saved to the user root at `~/.b127/clips` (or with an override path). 

```
# file list of generated clips
file '/path/to/file1.wav'
file '/path/to/file2.wav'
file '/path/to/file3.wav'
```

```
ffmpeg -i file.mp4 -ss 00:01:00 -t 40 clip.mp4 # grab 40 seconds from 1m
ffmpeg -i file.mp4 -ss 00:01:00 -to 00:01:40 clip.mp4 # grab between 1m and 1m40s
ffmpeg -i <Source> -ss <Start> -to <End> <Destination>

ffmpeg -f concat -safe 0 -i mylist.txt -c copy final.mp4
ffmpeg -f concat -safe 0 -i <List> -c copy <Destination>
```

### Entry Clip Reversal

There are two scenes in 'Stargate Atlantis' where Hermiod speaks in reverse, uttering [the following lines (yt comment)](https://www.youtube.com/watch?v=83CT0r2Db5g&lc=Ugwly7n_qhSewMaZ5sh4AaABAg):
- these humans are infants
- the incompetence of these humans is beginning to make me angry

There is a possibility that the extracted clips can be reversed but it may require the extra step to ensure that happens.
- ["audio reverse" flag](https://ffmpeg.org/ffmpeg-filters.html#areverse)
- [video "reverse" flag](https://ffmpeg.org/ffmpeg-filters.html#reverse)

### Entry Mapping Extension?

Focusing on music covers / remixes to use an existing transcript and modify the offset or speed to match the new record.

```
# target the folder, to use the same mappings
# @bucket implies other repositories / collections can be made available and hooked into as dependencies
uses: [@bucket]/path/to/transcript
# use of ./ indicates it is partially relative, from the bucket base path
uses: ./path/to/transcript
```

FFMPEG Arguments:

- `-filter:v` with `setpts=PTS{scale}` where scale is a factor at which the speed is modified (\* for increase, / for decrease - followed by a float).
- `-filter:a` with `atempo` as a repeating argument to modify the progression of the audio track.
- `-filter_complex` is a third argument which uses a combination of the two with an expression format to aggregate the audio and video channels.

```
speed: *1.25
speed: /1.25
```
## Structures

| Variation | Difficulty* | Description? |
| --------- | ----------- | ------------ |
| Sentences / <br>Subsections | Easy | Easiest to construct from existing content, either via WebVTT or matching to audio. |
| Words | Hard | Requires individual matching of each word, might not allow overlapping speakers. |
| Syllables | Extreme | Requires understanding of word structure and sentence flow. |
| Letters | Insane | Timestamps won't be provided, cannot be used by the video compiler - intended to research dictionary words. |

`*` = Relative difficulty

## An *unwritten* policy

All content generated from this should not be published onto **ANY SOCIAL MEDIA SITE** without the neccessary approval from the original creators with some form of written approval either by email, letter, etc. (or by reading their terms to check if such is OK.) I do not want to see it and I do not want to know that you have it, but it is worth the effort in disclosing such use.

If content generated from this library is published with such approval, I would expect the creator / uploader to disclose that a program was used to generate the content - for both viewer and legal purposes.

As a scripter / programmer myself, I acknowledge that this is likely to be used for exactly that and that I am not to be held liable for another's actions in how they operate (i.e. republishing of content without permission, attempts to obfustercate visual or audio source to mitigate copyright infringement, etc. etc.) - there is not enough I can do by myself or with the support of a community to stop the act of piracy. But it can be discouraged within the project details and it most certainly will not be used as a defence in court.

This project is of my own interest to understand how words and phrases are connected with each other and how a neural net could use the generated word mappings to generate its own set of connections. While it is of personal venture, it can be scoped for educational use (considering that is how it was created).