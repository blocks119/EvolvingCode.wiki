Welcome to the EvolvingCode wiki!
![](https://user-images.githubusercontent.com/19293388/160308709-90a9a7bb-aadb-4feb-b9fa-44234676ce29.png)

This is a small project I'm working on with the aim to produce code that can evolve through natural selection , The project is written in java but the evolving coding language is entirely made up for the purpose of this project with no 'syntax' - just a series of functions and parameters to go with them, both of which can be randomly mutated.


The project works on a grid system - a two-dimensional array is filled with randomly generated cells - each containing an initially random 'Code' as well as some other data such as how long the cell has been around and its colour.

Each iteration of the simulation each cell has to 'defend' against a random one of its neighbours. The attacking cell runs it's code first. If the attacker's code fails to run for long enough then the attacker's health is decremented but the defending cell remains. If the attacker runs it's code successfully then the defender tries to run it's code - If it is also successful then it gains some health but if not it dies and is replaced with a mutated copy of the attacking cell.

The functions available in the coding language of the cells(as of now) are 1: Suicide  2: copy code from one location to another(including between cells, based on parameters provided) and 3: go to another location in the current organism's code before continuing execution from there

Using these 3 functions the cells can kill each other (by inserting a suicide function into the opponent), develop resistance to suicide functions inserted by attackers (by evolving a different starting location in the code or by evolving a function(type 3) to redirect away from the affected area of code) and some individual genes (type 2) can also spread themselves from cell to cell without either cell being defeated, much like a biological virus.