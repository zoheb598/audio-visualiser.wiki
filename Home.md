# What is it ?
It's an audio visualiser, this means it reacts in real-time to the music that's added into the data folder (You have to reference the song name within the program in setup). Below are features the program has.
* A pulsing cube in the centre of the screen. This cube grow's and shrink's depending on the volume of the music {Watch video of class to confirm this is true}. The cube also changes colour depending on the volume. Lastly, it continuously rotates.
* A circle that follows the mouse. It pulses depending on the volume of the song.
* Four small cubes located at the top left and bottom right corners, two cubes are in each. The cubes will move around the screen, specifically around the centre of the screen. The two cubes are mirrored to move opposite each other. They move every time there's bass.


# What are the controls?
Everything is done in real time so you can relax and enjoy the animations. If however you want something to do, move the mouse and watch the ring around your mouse not only follow but react to the music playing by growing and shrinking.


# How to make it run?
With processing open, press ctr+r or press the run button located at the top left of the processing application. 

# Things we were proud of
The four cubes took Sibs a lot of research and assistance from me (Zoheb) to get working. After it was functional we still weren't satisfied with it. The problem was it would sometimes go berserk every time the song reached our designated frequency. The fix for this was adding timer in the form of a counting variable. This variable increases by one every time the frequency goes over 44, after the variable reaches a value of five, it enables the code that calculates the random positions the cubes will move to, after doing this, the variable resets to zero and repeats the process.
Before the four cubes reacted to bass however, they randomly moved when the player pressed a button. We're proud that this very complicated code that is the bass cubes, started out very simple but ended up evolving into something beautiful. 

# What each member did

Zoheb: Made the cube that rotates in the centre of the screen. Made four cubes that move randomly across when there's keyboard input. Wrote the github wiki and helped fix the four bass cubes.

Siba: Made the ring/circle that follows the mouse. Added the code for bass and made it functional so the four cubes react to bass instead of keyboard input.


