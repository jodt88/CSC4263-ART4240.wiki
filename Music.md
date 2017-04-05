# Music

The background music (BGM) will be interactive in Innkeeper instead of existing by default in the background (like in most games). BGM will be totally dependent on the minstrels who are present at the inn. As more minstrels are obtained during the game, the score will fill out and the music will grow more rich. Each minstrel will play a different instrument, and each minstrel will affect game play by means of positive in-game effects.

## Instrumentation

The instruments (dependent of minstrels) that will be provided as a part of the score are:

* Harpsichord/Piano
* Recorder (representing the Flute)
* Acoustic Guitar
* Ukulele (representing the Lute)
* Hollow Electric Bass (representing the Acoustic Bass)

## Acquiring Minstrels

Upon starting the game, a pianist will be provided at no cost, and will play a harpsichord which pre-exists at the Inn. 
At the end of an in-game day, the player will have the opportunity to hire more minstrels via the upgrade store. Minstrels will cost a base amount of gold, and once hired, cannot leave and do not cost any additional payments (i.e. they are now enslaved to your inn). Since a pianist is there by default, you can instead upgrade the harpsichord to a piano.

## Physical Location and Sound Availability

Once hired, minstrels will appear in one of the rooms of the inn based on their function: the flutist and guitarist perform in the bedroom and the lutist and bassist perform in the drinking room while the harpsichord/piano remain in the lobby. They do not move from their places once they have been hired. Each instrument can be heard at full volume in the room in which they are being played. While in a room in which an instrument is not playing, the volume will decrease slightly to mirror this and also allow the natural ambiance of these rooms to be prevalent (See Audio Effects – Ambiance).

## In-Game Effects 
The five minstrels will offer the following perks:

* Flutist – Increased patron sleep speed
* Lutist – Increased patron drinking speed
* Guitarist – Increased bed clean-up time
* Bassist – Increased table clean-up time
* Upgrade Harpsichord to Piano – Increased profit from patrons by 10%

All of these effects occur by changing a global variable in the game code

(ex: global int bedCleanSpeed = bedCleanSpeed * 1.5)

## File Types

All BGM will be stored/loaded in the MP3 format. The music itself will be stored in single-instrument tracks, allowing the music to be easily layered as more minstrels become present. Audio will be directly connected to the minstrel object within the game, and the start of every new song will be controlled by a script.
