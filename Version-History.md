# Alpha 11- The Job Update Pt. I
This version introduced jobs. You can get a job, earn money and get stable employment. 

The update also introduced a major UI change that makes the game look a lot better than the previous builds. A new logo was also included.

This was the update that introduced in-game changelogs. 
## Jobs
There are 32 possible jobs, each requiring certain qualifications. You choose a job in the Occupation > Jobs menu, which lists all jobs you can get. Once you get a job, you earn money every year. The update did not, however, allow you to retire, meaning you would have to work for the rest of your life.

## UI Changes
The UI was overhauled, replacing the logo and changing the symbols used in the progress bars and line breaks. 

Fact: If you set alt_ui to 1 instead of 2, you get a hidden theme that was never used. If you set it to 0, you get the old theme.

# Alpha 12 - The Job Update Pt. II
This version added quite a few things, making it by *far* the largest update at the time of release.
## Teenage Stage
The update added a teen shop, which allows you to spend money on commodities. There is nothing permanent to buy, except a fake ID.
### Fake ID
The fake ID costs `£450` and can be used to access the Fake ID hub and buy certain items in the Teen Shop.
### Fake ID Hub
The Fake ID Hub allows you to:

- Buy alcohol and tobacco
- Gamble
- Play the lottery
- Extract money from the savings account your father kindly added money to in order to fund your Uni degree
- Etc.
## Lottery Tweaks
The lottery was tweaked to make it more fair. You are more likely to win and is the source of an infinite money glitch [(See here for the glitch)](https://github.com/WinFan3672/OpenLife/wiki/Guides#infinite-money-glitch-alpha-12).
## Jobs
Jobs were given a lot more content. 
### Pensions
After working for 20+ years, you could get a pension. You do not work and earn 50% of your wage for the rest of your life.

[You could have a pension at 38 and go back to the same job and you essentially earn 50% more money]
### Promotions
Every 5 years, your salary increased. The `Effort` meter would not be added until a later update.

## Save Game
This was the first build of OpenLife with a fully working savegame. While many builds did have a partial save game in the form of `OLL` files, loading the game was impossible, since most game data was not saved. Alpha 12 rectified this by introducing a new save file format [`OLL2`] and allowed for loading the game.

Unfortunately, 3 variables were not saved, which meant that the Freelance Work and Relationships menus were broken.

[FYI: They were `did_tutor`, `mother_rel` and `father_rel`]

## Anticheat

The anti-cheat was given a huge upgrade. [Article coming soon]

When a user manages to exit to the Python interpreter on specific IDE's, the Anticheat would detect this and wipe the entire game from Python's scope. 

## Minor Changes
- Custom Forenames and Surnames
- Loans and Savings Accounts
- Stats now increased by between `-10%` and `10%` each year

More changes can be located by [getting the changelog](https://github.com/WinFan3672/OpenLife/files/9741800/alpha-12.txt).

## Alpha 12.1 and 12.2
These were minor updates that fixed typos and improved formatting.
### 12.1
12.1 fixed 2 typos in the game.
### 12.2
12.2 was the first release to use [`Black`](github.com/psf/black) in order to format the code more neatly.