# Journal
### A journal for the reviewers about the development process of the game
---

## 20/11/2026  
Entry 1  
Found out about journal.md from stelle lol

Until now, most of the stuff had been building and modelling of the first 6-7 stages

<img width="1322" height="562" alt="image" src="https://github.com/user-attachments/assets/f03b87d5-0419-4796-b1a5-5a8ecb5f72c9" />

### Checkpoint system

<img width="322" height="219" alt="image" src="https://github.com/user-attachments/assets/4b952395-c9c3-47f8-8c61-7fef02f6633b" />
<img width="322" height="219" alt="image" src="https://github.com/user-attachments/assets/b9f528b0-02f9-4e28-9635-a5fe9ce1fe09" />

This one took a lot of time, and most of it went into the dumbest bug fixing :sob:...  
The system is in localscript, it stores ur currentCheckpoint ofc, but it also changes your skybox to match the stage theme.  
When you touch a new checkpoint, it plays a ding sound, changes the checkpoint material from neon to plastic and disables the particles.  


### Stage 2: Clouds and Rainbows

<img width="680" height="484" alt="image" src="https://github.com/user-attachments/assets/c28249f2-93a8-4228-ada9-09531f48457b" />

A localscript makes the cloud/rainbow transparent in about 2 seconds when player jumps on it, turns CanCollide false at transparency 1, and in 4 seconds, the platform comes back.

### Stage 4: Binary hacker stage ouu

<img width="842" height="534" alt="image" src="https://github.com/user-attachments/assets/7e8149b8-089b-4561-929f-327d294dd702" />

The red parts are killbricks, touching them kills u, it has a debounce too.

### Hackatime hours: 2h 46m
---

## 22/11/2026
Entry 2
Small Progress/updates, no new stages  

### Re-done Stage 4: Ouuu binary flashing hackerr stage  

<img width="838" height="332" alt="image" src="https://github.com/user-attachments/assets/f69fcb81-d23a-4621-8dd3-c170eb31a919" />

The platforms are now divided into 2 groups, they alternatively become intangible and gray

### Re-done Stage 3: Planet leaps

<img width="783" height="453" alt="image" src="https://github.com/user-attachments/assets/30d1b065-347f-4e53-9448-3c7030876787" />

Instead of boring normal jumps, your gravity becomes lower for the stage and then reverts once u move to the next stage

### New feature to Stage 6: Furniture

<img width="820" height="507" alt="image" src="https://github.com/user-attachments/assets/5f35fcd9-d7cd-43eb-aa59-be276ca98378" />

One of these pieces of furniture isnt very stable, it may fall

### New feature to Stage 7: Cars Chaos

<img width="915" height="549" alt="image" src="https://github.com/user-attachments/assets/e23cd7d7-592b-4e81-82f1-6a334d355f9b" />

Theres an oil spill which makes u trip over for a few seconds, jumping over the cars is a smarter move

### Hackatime hours: 4h 20m
---

## 30/11/2026
Entry 3  
New Stages

### Stage 7: Cars Chaos

<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/d8285458-2ac9-42f7-98fb-35c4bcf455c7" />
<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/7b3ec562-b7ae-44a5-9061-528b257dafee" />

Changed to single mesh car models, detailed models are hard to tween 😭
Completed the other side, now cars zoom by and u have to avoid getting hit by them.

### Stage 8: Hardware stuff (don't have a name yet)

<img width="923" height="579" alt="image" src="https://github.com/user-attachments/assets/60f4bc2e-94fe-413c-984a-362435254ea1" />

Comically large resistor was very much needed. The LEDs light up btw.

### Stage 9: Color Blindness test 💀

<img width="874" height="478" alt="image" src="https://github.com/user-attachments/assets/50265d01-ab09-4725-885d-345ba5d5400a" />

Simple stage nothing special.

### Stage 10: VOLCANIC RIFT 🔥🔥 

<img width="930" height="603" alt="image" src="https://github.com/user-attachments/assets/df141d5f-212f-4a2e-a0bc-863de49068f4" />

Lava tide rises and falls, have to make it across without getting burnt.

### Stage 11: Timed Button stage

<img width="716" height="575" alt="image" src="https://github.com/user-attachments/assets/ec664b4e-c09d-40e4-95f4-cc651e8d11c3" />

You click the button and try to reach the next stage within 11 seconds

### Stage 12: Midnight forest

<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/29c22601-809a-41d3-a7b0-81fcca28e499" />
<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/a015a751-6238-4cdd-8683-8556883aa336" />

You are given a flashlight and have to make it across a forest lined with a bunch of beartraps at a new moon midnight

### Hackatime hours: 8h 34m
---

## 17/12/2026
Entry 4
New Stages, so latee

### Stage 13: Phantom Keys

<img width="500" height="350" alt="image" src="https://github.com/user-attachments/assets/4cd392d6-a1e4-4c05-b6f7-8e0fa4ccd1b1" />
<img width="500" height="350" alt="image" src="https://github.com/user-attachments/assets/90fa8d87-d20f-44f8-87e4-f06e4e3f139c" />

Keyboard keys that press down with coloured LEDs that switch on to show hyper chroma colours 🤣

### Stage 14: Ultra high security system

<img width="693" height="519" alt="image" src="https://github.com/user-attachments/assets/d0ebf516-68cd-4590-8a2c-63cabba46892" />

Moving lasers and a blaring alarm that goes off if the player missteps. 
I can't get it to change speed midway. I have to cancel the slow lasers function and make the fast lasers function overwrite it when a player touches the laser.

### Stage 15: Lava Dungeon

<img width="500" height="350" alt="image" src="https://github.com/user-attachments/assets/a8527947-e1d3-4095-aab7-852e0a677484" />
<img width="500" height="350" alt="image" src="https://github.com/user-attachments/assets/13905aac-e7a3-4f37-b31a-8876cb3e84a2" />

A dungeon themed level with swinging axes, crushing spike traps and a broken pathway.  
Idk how to do CFrame orientation for the axe, it has a killpart welded to it and it can only move with the orientation not rotation.  
Plans on adding some other stuff to it later.

### Stage 16: Prison Escape

<img width="500" height="350" alt="image" src="https://github.com/user-attachments/assets/77f84344-cf18-40f3-b778-293ad6c968f3" />
<img width="500" height="350" alt="image" src="https://github.com/user-attachments/assets/448d3b77-f856-47fc-8e7c-929f33693a25" />

AN ESCAPE ROOM OMG PHANTOM ESCAPE ROOM JAIL THEMED OUUUUUUUU BLACK AND WHITE OUUUUUUU.
You have to find a way to escape the room. (secret)

### Stage 17: The Dumb Quiz

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/0d934936-51a2-47f9-9e64-09639aa08e52" />

A simple quiz, with a little twist at the last question.
I like how this one is colourful and fresh looking. Didn't realise most level have been dark and gloomy lol. A nice change of pace honestly.

### Hackatime Hours: 14h 30m
