## TODO

* Build alternate keyboard visualization for microharmonic.com which looks like microtonal-diagrams, use this to play lines in different EDOs in presentation
  * ALSO have it display frequency OR cent value on a chart above it
* [Develop slides](https://docs.google.com/presentation/d/1ETJkmYeGpEfdWkBxtSEofbPi1aCC0L_82uTEB4VuUhY/edit#slide=id.g4e6ea79f95_0_103)
  * Generate diagrams with https://www.kevinqi.com/microtonal-diagrams/
  * Get stuff from blog post https://medium.com/p/2e4b6ad441ca/edit
* Use https://codesandbox.io/s/wo1p4100ow to play regular piano
* Get microharmonic.com working again, pare it down (unlink composer for now)
* Transcribe a bit of the Kirby song in 24EDO
* Transcribe The Juggler in 19EDO
* Transcribe Sevish Droplet?
* Submit talk
  * WaffleJS
  * Nerd Nite

## Presentation name

* Anything but 12 - the world of microtonal music

## Presentation outline

Briefly describe what microtonal music is.

* Load up [react-piano](https://www.kevinqi.com/react-piano/). On a piano keyboard, if you play notes step by step, you have 12 steps until you hit the same "pitch" again - a note that sounds the same, but "higher". Show diagram of an octave split into 12. [Terminology] The "interval" between each of these 12 steps is called a "half step" or "semitone".
* So what about the notes between these 12 steps? That's what "microtonal music" is about - it explores smaller intervals than the standard half step, or simply different ways to divide up the octave. This "division of the octave" we'll call a "tuning", and we'll call the standard 12 evenly-spaced note tuning, "12 EDO", or "12 equal divisions of the octave".
  * Draw 12EDO as lines dividing a horizontal bar
* One straightforward way to do this is just to stick notes right in between each 12EDO note. (Draw this)
* Play [Kirby Superstar (24EDO, quartertones)](https://www.youtube.com/watch?t=129s&v=3oL5QKNDT8g). Play a small transcription of it on [microharmonic](https://microharmonic.herokuapp.com/)


Play a bunch of examples to explore different tunings.

* Sevish - Droplet (53EDO, orwell[9]) https://www.youtube.com/watch?v=xVZy9GUeMqY
  * orwell[9] = 1, 1.09, 1.166, 1.25, 1.28, 1.375, 1.5, 1.75
* The Juggler - https://soundcloud.com/aaron-krister-johnson/the-juggler
  * Play it, then try to play it on normal piano, then try it on 19edo piano. TRANSCRIBE in 19edo
* Sevish - What Year Is This? (19EDO + just intonation) https://youtu.be/hjCQcwqK9wE
* Easley Blackwood - 16-notes Andantino (16EDO) https://www.youtube.com/watch?v=odTIoRzbDhA
* Tom Price - 18EDO brief counterpoint loops (18EDO) https://soundcloud.com/tomprice719/sets/18edo-brief-counterpoint-loops
* Brendan Byrnes - Piece for two 22EDO electric guitars" (22EDO) https://www.youtube.com/watch?v=35ZTvwQG-oA
* 72-EDO algorithmic IDM in Pure Data
 (72EDO) https://www.youtube.com/watch?v=d4t5B6nPQGg
* ClubhOuseFunk - (19 EDO - microtonal funk) -- DMT https://www.youtube.com/watch?v=6ODu-7eD0-s
* November Forest (15EDO) https://soundcloud.com/sphinite/november-forest
* Pop song (Joan Temperament) https://soundcloud.com/jollybard/pop-song
* Little Dragon - Nightlight https://www.youtube.com/watch?v=hYoqmekjTIU
* Sevish - Make a Dream (11EDO) https://youtu.be/kuwv7qH4s6U?t=40
* Sevish - Longaway People (11EDO) https://youtu.be/VjJgk9r_A_M


Talk about the science a bit

* How intervals and frequencies work (logarithmic), cents, etc
* Non-EDO tunings. Just intonation - what it looks like vs 12EDO.

Talk about code to implement it

* Go over the js code needed to play microtones (livecoding?)

---- 

## Brainstorming / scratch area

talk ideas

* put on sevish and ask audience what they hear different. bring own bose speaker
* demonstrate microtones with otomatone
* demonstrate what the most common microtone software looks like (crazy)
* show the illuminati images

music to play ideas

* funny clip arthur - https://youtu.be/taCNT81k1v8
* Fuck it we'll do it live! (Middle eastern fusion) https://considerthesourcemusic.bandcamp.com/track/moisturize-the-situation-2
* Interwoven symphonic https://soundcloud.com/ulfurh/interwoven-slow-tectonics-premier
* 21EDO microtonal industrial https://www.reddit.com/r/microtonal/comments/8sa97q/microtonal_industrial_if_thats_a_thing_21_edo/
* 19EDO piano piece https://soundcloud.com/sintel-music/piano-piece-in-19-edo
* Microtonal guitar duo https://youtu.be/JT0z2nOyUlg
* LydianDance/PhrygianNeut.Dance
17EDO https://soundcloud.com/aaron-krister-johnson/lydiandancephrygianneutdance

## References

* A brief introduction to microtones on Bandcamp https://daily.bandcamp.com/2018/06/25/a-brief-introduction-to-microtonal-music-on-bandcamp/#more-90883
* Good intro on microtones, going into 19 TET https://www.youtube.com/watch?v=-R9DX_-2JH0&list=PLha3CFvr8SzwlDpGL9MrJcoN8xOHyowsw
* /r/microtonal subreddit https://www.reddit.com/r/microtonal