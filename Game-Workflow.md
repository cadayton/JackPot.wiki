To view the current winning game numbers and verify that everything is setup correctly enter the following command.

    PS> Get-JackPot -online

The output should appear simliar to this.

![Current](https://github.com/cadayton/JackPot/wiki/Images/Current-Games.png)

If errors occurred executing the above command, then resolve the issue before executing anyother commands.

The above command invokes a web request to http://www.walottery.com/WinningNumbers and extracts the game data to be displayed on the PowerShell console. No data on your local computer is updated when running this command.
***

