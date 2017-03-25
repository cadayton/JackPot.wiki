PowerShell script for displaying and picking Washington State lottery game winning numbers.
***
To get detailed help information and/or examples of executing **Get-JackPot.ps1** can be
displayed by entering, the following command.

    PS> get-help Get-JackPot -full

The first execution should specify the '-update' option.  This will create the history file,
named, **JackPort-Results.csv** in the execution folder location.

   PS> Get-JackPot -update

***
Example 1:

   PS> Get-JackPot

Display the last 12 entries in the history file.
***
Example 2:

   PS> Get-JackPot -online

Queries the Washington Lottery website for current game results and displays the
results on the console.
***


