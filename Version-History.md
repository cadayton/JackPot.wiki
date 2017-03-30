Date | Version | Description
---- | ------- | -----------
03/27/2017 | 2.1.0 | Added feature to evaluate picked numbers against winning numbers.
03/24/2017 | 2.0.0 | Added feature to generate a set of winning numbers.
***

** Code Structure **

The code structure of the **Get-JackPot** script (spacing, indentation and etc... ) is influenced on how Visual Studio Code does code folding.  The code folding feature in vscode is something I try to leverage has much as possible.  When opening the script in vscode, my first command is always 'Ctrl+K+0'. This will colapse the 700 hundred lines of code so it can be displayed on a single page.

![JackPot](https://github.com/cadayton/JackPot/wiki/Images/VScode.png)

** Modifying the game selection numbers **

The selection of game numbers is randomly choosen based on a set of numbers defined in an array collections of objects containing 2 or 3 fields separated by a comma depending on the game.

![Numbers](https://github.com/cadayton/JackPot/wiki/Images/GameNumbers.png)

The $HotArray definition as shown above consists of a set of numbers that are most frequently choosen for each game.  The first field is always the game name and the second field in always a pool of numbers that will be randomly choosen for the game.

PowerBall and MegaMillion are unique in that they have a second set of numbers upon which a random selection of a single number is performed.
