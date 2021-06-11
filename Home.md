## Welcome to the Lifts wiki (made by [@Wdavery](https://github.com/Wdavery))

### Table of contents
 - [Lifts](#lifts)
 - [Utilities](#utilities)
 - [How to build a lift](#how-to-build-a-lift)

### Lifts
Lifts are machines that can transform blocks in front of it into a platform that can move entities vertically. They can be controlled using redstone, lift buttons, and screens.

Name | Speed | Range | Input | Consumption/Block | Capacity
---:|:---:|:---:|:---:|:---:|:---:|
Stirling Lift | 1x | 16 | Burnable Fuel | 100 fuel ticks | 32k fuel ticks
Electric Lift MK1 | 1.2x | 32 | 32 E/t | 100 E | 32 kE
Electric Lift MK2 | 1.4x | 64 |  128 E/t | 100 E | 64 kE
Electric Lift MK3 | 1.6x | 128 | 512 E/t | 100 E | 128 kE
Electric Lift MK4 | 1.8x | 128 | 2048 E/t | 100 E | 256 kE
Electric Lift MK5 | 2x | 256 | 8192 E/t | 100 E | 512 kE

### Utilities
Name | Note
---:|:---:|
Lift Button | Wirelessly calls a linked lift
Screen  | Provides an interface for interacting with lifts
Screen Charger | Wirelessly charges linked screens
Linking Tool | Used to establish links between Screens, Buttons, Chargers, and Lifts
Lift Detector | Emits a Redstone signal when a linked lift has its platform

### How to build a lift
- Place a lift on the ground—the yellow striped side is the platform side.
- A valid platform must:
	- have a rectangular shape
	- contain a maximum of 25 blocks
	- have a single type of block along the outer rim
- Place another lift at the desired level above or below the first, with the stripes facing the same side. (Same X and Z coordinates, different Y)
- Power all the lifts. 
	- Stirling lifts are powered by opening their GUIs and placing a burnable fuel (wood, coal, etc.)
	- Electric lifts are powered by external mods. Compatible mods include: [Tech Reborn](https://www.curseforge.com/minecraft/mc-mods/techreborn), [Industrial Revolution](https://www.curseforge.com/minecraft/mc-mods/industrial-revolution), [Modern Industrialisation](https://modrinth.com/mod/modern-industrialization) and [Extra Generators](https://modrinth.com/mod/extra-generators)
- Move the platform by applying a redstone signal to the lift at the desired location. 
	- Mind the range limit of the lifts, and ensure they have enough power: 
		- Stirling Lifts use 100 fuel ticks per block traveled
		- Electric lifts use 100 E per block traveled
- The lifts can also be controlled using a `Lift Button` or `Screen`
	-  To link a `Lift Button` or `Screen` to a lift, shift-right-click a lift with a `Linking Tool` and right-click the button/screen
- Screens need energy to operate—using external mods, power them directly or link them to a powered `Screen Charger` (with a `Linking Tool`).