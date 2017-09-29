Sonify a twitter timeline.

* Generate soundtrack for the tweets. The tweet is the "Lead vocalist".

* Generate soundtrack for the timeline.

The soundtrack: get it from music libraries! (Deezer has 30s samples, but they might contain the vocals...) Use the Freesound API?

Use MusiMap to find the moods corresponding to words in the tweet.

Library for speech synthesis: Tacotron. (https://github.com/zuoxiang95/tacotron-1)


Minimum interface
=================

One input text box. You write (or cut-paste) arbitrary text in, and it gives you some neat music and the synthesized voice.


Pipeline
========

1. Obtain sequence of input texts.
1.1 The primary source should be Twitter timelines. (Comment threads?)

2. Generate music for each text.
2.1 Extract features from tweet
(Retrieval-based pipeline)
2.2 Query corresponding database (MusiMap, because it has moods -- then: search for a sample)


(Synthesis-based pipeline)
2.2 Synthesize music based on the features..?

(Handcrafted pipeline; also backup)
2.2 Use the moods to retrieve a pre-built sample. (Also, this is the backup option.)

3. Synthesize the voice.
3.1 If possible, do this locally (minimum version: take the pretrained tacotron-1, warp it)
3.2 Better options: WaveNet API...? probably nonexistent, LyreBird API (?)
