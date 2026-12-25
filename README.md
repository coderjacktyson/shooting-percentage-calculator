# Calculate Shooting Percentage

Shooting percentage shows how efficiently a player turns field-goal attempts into made baskets, and it is one of the first statistics coaches check after a game. A player who makes nine shots from fifteen attempts has shot 60%, which immediately tells a clearer story than points alone. This small, dependency-free project explains the idea in plain language and includes a working calculator built with HTML, CSS and JavaScript. For a ready-to-use online version, try the [shooting percentage calculator](https://percentagedecreasecalculator.com/shooting-percentage-calculator/). It works instantly, displays the result clearly, and helps players, coaches and fans compare performances fairly across games, tournaments and whole seasons without spreadsheet errors.

## What it means

Shooting percentage, often called field-goal percentage, is the share of attempted shots that go in, expressed out of one hundred. It covers two-point and three-point field goals together unless a statistic is labelled more specifically, such as three-point percentage. It does not measure how many points those shots produced, how difficult they were, or whether a player chose good shots, so it should be read alongside volume and shot selection. A guard who shoots 45% on many contested attempts may be helping a team more than a player who shoots 60% on only two easy layups. Still, as a quick measure of accuracy and consistency, it is hard to beat. Tracking it over time reveals slumps, improvement after training, and the effect of fatigue or stronger opposition. Because it is a percentage, performances from short school games and long professional games can be compared on the same scale, provided the number of attempts is also kept in mind.

## Calculator

The calculator in this repository asks for two numbers: shots made and shots attempted. Enter nine made shots and fifteen attempts, press Calculate, and it returns 60%. It also shows the working, so you can see the division and multiplication rather than trusting a mystery result. The same method works for a single quarter, a match, a tournament or a season, as long as both totals cover exactly the same period. If attempts are zero, the percentage is undefined rather than zero, because no shot has yet been taken.

## The formula

The formula is shooting percentage = (shots made / shots attempted) x 100. Divide the successful shots by every field-goal attempt, then multiply by one hundred to convert the decimal share into a percentage. For nine made from fifteen, the share is 9 / 15 = 0.60, and 0.60 x 100 = 60%. Rounding is a matter of presentation: one decimal place is common for season statistics, while whole numbers are usually enough for a single game. Keep the unrounded totals if you plan further calculations. Never work backwards from a rounded percentage to guess made shots when the original counts are available, because small rounding differences can change the count. The formula is simple, but its reliability depends entirely on recording attempts consistently, including blocked shots that count as attempts and excluding free throws, which belong in their own percentage.

## Examples

If a player makes 9 shots from 15 attempts, the calculation is 9 / 15 x 100 = 60%, an excellent return for most levels of play. A quieter night of 7 made from 20 attempts gives 7 / 20 x 100 = 35%, showing that the player scored but needed many possessions to do so. Over a season, 420 made shots from 900 attempts gives 420 / 900 x 100 = 46.666...%, normally reported as 46.7%. That season figure is more trustworthy than any single game because the larger sample smooths out lucky streaks and difficult match-ups. You can also compare two players with different workloads: 12 from 24 is 50%, while 8 from 14 is about 57.1%, so the second player was more accurate even though the first made more baskets. Always report attempts beside the percentage so readers can judge the sample size for themselves.

## How to use it

Open index.html in any modern browser, enter the shots made, enter the shots attempted, and click Calculate. Check that made shots cannot exceed attempts; if they do, one of the numbers has been copied incorrectly. For a season total, add all made shots together and all attempts together first, then calculate once. Keep free throws in a separate column, and record three-pointers separately if you want that breakdown too. The result appears immediately and no data leaves your device, so it is safe for school, club and coaching use.

## Common mistakes

The most common mistake is including free throws in either total. Free throws are uncontested, are taken from a set distance, and are reported as free-throw percentage, so mixing them in inflates or distorts field-goal accuracy. Another frequent error is averaging game percentages instead of using season totals. A player who shoots 1 from 1 in one game (100%) and 4 from 20 in the next (20%) has not shot 60% overall; the true figure is 5 from 21, about 23.8%. Averaging percentages gives small games the same weight as large ones. People also forget that a made shot still counts as an attempt, so attempts must always be at least as large as makes. Finally, do not compare percentages without considering shot type, because three-point attempts naturally succeed less often than close-range shots.

## FAQs

### What is a good shooting percentage?

It depends on level and role. Around 45% to 50% is strong for many guards, while centres shooting close to the basket often exceed 55%. Youth and school players should focus on steady improvement rather than professional benchmarks.

### Does shooting percentage include free throws?

No. Field-goal percentage includes two-point and three-point attempts only. Free throws have their own percentage, calculated as free throws made divided by free throws attempted, multiplied by 100.

### Can shooting percentage exceed 100%?

No. Made shots are part of attempts, so the highest possible value is 100%, reached only when every attempt goes in. A result above 100% means the inputs have been swapped or recorded incorrectly.

## Conclusion

Shooting percentage turns made and attempted shots into one clear measure of accuracy. Divide makes by attempts, multiply by one hundred, keep free throws separate, and combine totals before calculating season figures. Used with attempt counts and sensible context, it helps players set goals, coaches plan training, and fans understand a performance at a glance. Open the included calculator, enter your latest numbers, and check the working for yourself.
