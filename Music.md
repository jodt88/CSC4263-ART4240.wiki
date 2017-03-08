#Music

The music will be interactive in Innkeeper instead of existing by default in the background (like in most games.) In-game music will be totally dependent on the minstrels who are present at the inn. As more minstrels are obtained during the game, the score will fill out and the music will grow more rich. Each minstrel will play a different instrument, and each minstrel will affect game play by means of positive in-game effects.

##Instrumentation:

The instruments (dependent of minstrels) that will be provided as a part of the score are

	+Harpsichord/Piano
	+Recorder (representing the Flute)
	+Acoustic Guitar
	+Ukulele (representing the Lute)
	+Hollow Electric Bass (representing the Acoustic Bass)

##Acquiring Minstrels:

Upon starting the game, a pianist will be provided at no cost, and will play a harpsichord which pre-exists at the Inn. 
At the end of an in-game day, the player will have the opportunity to hire more minstrels via the store interface. Minstrels will cost a base amount of gold, and, once hired, cannot leave and do not cost any additional payments (i.e. they are now enslaved to your inn.) Since a pianist is there by default, you can instead upgrade the harpsichord to a piano.

##Physical Location and Sound Availability

Once hired, minstrels will appear in the lobby of the inn the next day. They do not move at all. The music can be heard at full volume in the lobby. In the two side rooms (bedroom and drinking room), the volume will decrease slightly to allow the natural ambiance of these rooms to be prevalent (See Audio Effects – Ambiance).

##In-Game Effects 
The five minstrels will offer the following perks:

	+Flutist – Increased patron sleep speed
	+Lutist – Increased patron drinking speed
	+Guitarist – Increased bed clean-up time
	+Bassist – Increased table clean-up time
	+Upgrade Harpsichord to Piano – Increased profit from patrons by 10%

All of these effects occur by changing a global variable in the game code

(ex: global int bedCleanSpeed = bedCleanSpeed * 1.5)

##File types

All music will be stored/loaded in the MP3 format. The music itself will be stored in single-instrument tracks, allowing the music to be easily layered as more minstrels become present. Audio will be directly connected to the minstrel object within the game, and the start of every new song will be controlled by a script.
