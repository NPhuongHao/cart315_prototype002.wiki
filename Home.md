## **Design Question:** How to turn the Tetris playground into an immersive environmental space that also engages a moving character?

### Questions for surveys:

* How intuitive do you find the game controls (buttons mixed with clicking)? --> Generally reasonable and practical, with interesting platform movements that resemble Tetris. The click input that changes the blocks’ movement proves to be awkward to some people, but completely reasonable the others.

* Did you experience glitches while playing the game? → The action prompt (that changes the blocks’ movement) is sometimes too slow or unresponsive. On the other hand, the character’s movements and jump speed are overly sensitive. Character doesn’t slow when the jump button is released (probably due to the asset’s momentum scripts).

* How hard do you find the gameplay? → The gameplay is not hard but intuitive and engaging nevertheless. It’s a simple mechanism that can be potential in making interesting puzzles.


--------------------------------------------------------------------------------------------------------------------
### Design questions, playtesting and troubleshooting notes:

* **Engaging Rigidbody objects as floating platforms** --> the Rigidbody component allows realistic physical interactions between two objects, but said objects completely fall apart when interacting with the player character. The temporary solution is to remove the Rigidbody component right after impact.

* **Transfering different variables and their values between scripts ** --> The provided solution was a pretty rigid system, but workable nonetheless.

* **On platform spawning** --> For now, the floating platforms are stacked into an existing array with predetermined elements. Thus, the platforms don’t stop generating when the player reaches the other side; they stack up on one side instead. Future modifications can use a shorter initial array and add up elements gradually as the player progresses. A distance detector can be used to stop the platforms from spawning.

* **Have to be very careful of the scripts’ naming system in C#** → The whole game broke when a device attempts to clone the repository from GitHub, as the script’s name and the corresponding class’s name were different.

* **What are the potential variations** 
The game can become more puzzle-oriented by placing “quest items” that require a specific platform arrangement in order to reach them. 
The “floating platforms” can adapt various designs to create organic pathways. 
Consuming the “task items” can change the next platforms’ size, speed and movement.

--------------------------------------------------------------------------------------------------------------------
### Resources and references
