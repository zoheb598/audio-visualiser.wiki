# What is it ?
It's an audio visualiser, this means it reacts in real-time to the music that's added into the data folder (You have to reference the song name within the program in setup). Below are features the program has.
* A pulsing cube in the centre of the screen. This cube grow's and shrink's reacting to the music being played. The cube also changes, reacting to different parts of the music with different colours. Lastly, it continuously rotates. There is also a smaller cube within it with slightly different settings but ultimately it does the same thing.
* A circle that follows the mouse. It pulses with the song.
* Four small cubes located at the top left and bottom right corners, two cubes are in each. The cubes will move around the screen, specifically around the centre of the screen. The two cubes are mirrored to move opposite each other. They move every time there's bass. They rotate and change colour.
* Bubbles/circles that pulse with the music, they change colour gradually as the fall down the screen.


# What are the controls?
Everything is done in real time so you can relax and enjoy the animations. If however you want something to do, move the mouse and watch the ring follow the position of your mouse.


# How to make it run?
With processing open, press ctr+r or press the run button located at the top left of the processing application. 

# Things we were proud of
Changing the four cubes to react to bass took Sibs a lot of research and assistance from me (Zoheb) to get working. After it was functional we still weren't satisfied with it. The problem was it would sometimes go berserk every time the song reached our designated frequency. The fix for this was adding a timer in the form of a counting variable. This variable increases by one every time the frequency goes over 44, after the variable reaches a value of five, it enables one of the conditions for the code that calculates the random positions the cubes will move to (the other condition being it reaches as frequency of 44), after doing this, the variable resets to zero and repeats the process.
Before the four cubes reacted to bass however, they randomly moved when the player pressed a button. We're proud that this very complicated code that is the bass cubes, started out very simple but ended up evolving into something beautiful. We are also proud that it took both of our knowledge and hard work in order to get this functional. The way we usually operated was one person worked on one thing, here however we both put the time in to get this working.

# What each member did

Zoheb: Made the cube that rotates in the centre of the screen. Made four cubes that move randomly across the screen when there's keyboard input. Wrote the github wiki, helped fix the four bass cubes and added the background bubbles.

Siba: Made the ring/circle that follows the mouse. Added the code for bass and made it functional so the four cubes react to bass instead of keyboard input. Added a smaller cube within the big centre cube that has a different rotation.

# Small note
The github we created ended up having issues with pulling and we didn't know how to fix it. We decided to send each other our code through discord and for me to update our github. Every time Siba made and update, it's noted as Siba's work in the github summary and title.


