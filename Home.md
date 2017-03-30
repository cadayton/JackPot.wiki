PowerShell script for displaying and picking Washington State lottery game winning numbers.

The current supported games are **PowerBall, MegaMillions, Lotto, Hit5, Match4 and DailyGame**.

To get detailed help information and/or examples of executing **Get-JackPot.ps1** can be
displayed by entering, the following command.

    PS> get-help Get-JackPot -full

***

Script | Description
------ | -----------
[[Setting up Get-JackPot | https://github.com/cadayton/JackPot/wiki/Setup]] | Installing & Configuring Get-JackPot
[[The Game Workflow | https://github.com/cadayton/JackPot/wiki/Game-Workflow]] | Routine steps and examples for playing a lottery game.

***

The first execution should specify the '-update' option.  This will create the history file,
named, **JackPort-Results.csv** in the execution folder location.

    PS> Get-JackPot -update

***
Example 1: **PS> Get-JackPot**

Displays the last 12 entries in the history file.
***
Example 2: **PS> Get-JackPot -online**

Queries the Washington Lottery website for current game results and displays the
results on the console.
***
Example 3: **PS> Get-JackPot -update**

Queries the Washington Lottery website for current game results and displays the
results on the console and updates the history file.
***
Example 4: **PS> Get-JackPot -game PowerBall**

Displays all the **PowerBall** historical records in an Out-GridView dialog.
***
Example 5: **PS> Get-JackPot -all**

Displays all game historical records in an Out-GridView dialog.
***
Example 7: **PS> Get-JackPot -game PowerBall -picker -count 3**

    PowerBall Game (1):  16 23 32 40 52 21
    PowerBall Game (2):  23 25 28 33 64 12
    PowerBall Game (3):  16 28 32 52 69 19

Generates 3 sets of winning numbers (maybe) for the game **PowerBall**.

The numbers selected are from a subset of the most frequently set of winning
numbers for each game.
***