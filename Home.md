# Welcome to the Allotment 3D wiki!

You will find here more information about project - in progress.

## Idea

Although the game was inspired by Lego Island, the place in Allotment 3D exists in the real world (of course there is no castle or pirate ship ;) ). In Poland, there is something like Polish Allotment Association (Polski Związek Działkowców). The users are not the owners, they pay for using the ground. In the past main goal was farming and producing vegetables and fruits. Older people still produce food, but it is also a place where they can spend their free time outdoor. Younger people usually invite friends and make barbeque. In the game you can see the simplified model of my parent's allotment.

![a1](https://user-images.githubusercontent.com/71113600/208848149-29a63f51-077a-428f-8479-c7eb1b378dab.jpg)
![S (5) — kopia](https://user-images.githubusercontent.com/71113600/208848200-613b0f2a-4985-49e6-9d04-ac6c309caf04.png)



## Development

During creating this project I found [LDraw](https://ldraw.org) system. I decided to use it to build all objects, because it's easier than coding cubes and shapes in three.js and brings many other possibilities.

Concept of chase camera for driving comes from [stemkoski](https://github.com/stemkoski/stemkoski.github.com/blob/master/Three.js/Chase-Camera.html)

## Problems

Q: _why didn't you use collision detection? in the game the player can go through the walls and you can park car inside the hill..._

A: I wanted to use it, but applying it consumes too much CPU resources - the game wouldn't be playable with this feature. Writing that I mean my machine, where my nephews can play the game.

* The game is noticeably slower (lower fps) when the player "looks" at a scene with many elements.
* The vehicles do move smoothly when accelerating.
