On June 10th 2019, FTC released [Game Manual I](https://www.firstinspires.org/sites/default/files/uploads/resource_library/ftc/game-manual-part-1.pdf) with the following new TBP calculation:

4.8.1 Calculating Rankings
...Average TieBreaker Points are calculated by adding the TieBreaker Points for each Match, then subtracting the lowest scoring Match (5-6 Matches, one Match is subtracted; 7 or more, two are subtracted) and then dividing by the total number of Matches played minus the dropped Match.

RP is also now based on averages instead of totals, but is still figured on Win=2, Tie=1, Loss=0.

I updated the simulator code to support the new TBP calculation via the TBPExpression option.  For 5 matches, use TBPExpress="Top(4, [LosingScores]).  For 9 matches, use TBPExpression="Top(7, [LosingScores])"

The simulator still ranks and reports teams on total RP and TBP, which in the end, will result in the same rank orders.  I did this to make comparisons with other models easier, and because changing this will take some time and I haven't decided if I really want to do that yet.  For now, when using the suggested TBPExpression, you'll get total TBP and RP instead of averages.  The rankings will be the same either way, and by using the totals, you're comparing apples to apples.

So, how does this new TBP rule affect the quality of rankings?  Almost none.  For small league events of 12 teams, things actually get worse.  Bigger tournaments see no improvement and World Championship 80-team events, it's less than a 2% improvement, but only in the correlation measurement.  The Top 7 figures show no improvement.

Here are the comparison summary graphs for various event sizes.  I ran 5000 trials and these are the average improvements for each event size. The new rule is represented as bars labeled "6-DropLowest".

The rules tested were:

0-Losing Score - The prior system of awarding TBP by losing team's score.<br/>
1-OwnScore - A team's own score is awarded as TBP, win or lose.<br/>
2-TotalScore - Win or lose, each team gets winner's + loser's score as TBP.<br/>
3-OwnPlusLosing - Each team gets their own score + loser's score as TBP.<br/>
4-TopHalfOwn - Each team's TBP is the total of the top half of their own scores (3 of 5 or 5 of 9).<br/>
5-HighestScore - Each team's Tbp is the highest of their own match scores.<br/>
6-DropLowest - The current 2019/2020 rule as described above.

The heights of the bars represent percent improvements of the measurements below.  A 100% improvement would mean we've achieved rankings where teams are perfectly ordered by OPR.  See [On Improving Ranking in FTC](https://github.com/cspohr5119/ftc-event-sim/raw/master/SupportingData/PDF/On%20Improving%20Ranking%20in%20FTC.pdf) for a full discussion on how measurements were calculated and validated.

OPRDiffPctImp - Improvement of the average difference between a team's final rank, and their rank if ordered by OPR.

OPRTop7PctImp - Improvement of the average number of top 7 OPR teams in the top 7 ranks.

OPRCorPctImp - Improvement of the average Spearman Correlation Coefficient between rank and OPR.

![12 Teams](https://github.com/cspohr5119/ftc-event-sim/blob/master/SupportingData/Images/12%20Team%20Tournament%2C%20Percent%20Improvements%20by%20Rule.png)

![16 Teams](https://github.com/cspohr5119/ftc-event-sim/blob/master/SupportingData/Images/16%20Team%20Tournament%2C%20Percent%20Improvements%20by%20Rule.png)

![24 Teams](https://github.com/cspohr5119/ftc-event-sim/blob/master/SupportingData/Images/24%20Team%20Tournament%2C%20Percent%20Improvements%20by%20Rule.png)

![32 Teams](https://github.com/cspohr5119/ftc-event-sim/blob/master/SupportingData/Images/32%20Team%20Tournament%2C%20Percent%20Improvements%20by%20Rule.png)

![64 Teams](https://github.com/cspohr5119/ftc-event-sim/blob/master/SupportingData/Images/64%20Team%20Tournament%2C%20Percent%20Improvements%20by%20Rule.png)

![80 Teams](https://github.com/cspohr5119/ftc-event-sim/blob/master/SupportingData/Images/80%20Team%20Tournament%2C%20Percent%20Improvements%20by%20Rule.png)

![Overall Average](https://github.com/cspohr5119/ftc-event-sim/blob/master/SupportingData/Images/Average%20Improvements%20Across%20All%20Events.png)

All these charts plus the raw results can be found on the Google sheet, [Ranking Study - TBP Test Cases with 2019 rule](https://docs.google.com/spreadsheets/d/1FmfRvHkPAhfLNGKR-5tGSIzW8pAvrkb5mn5JnViVVZ8/edit?usp=sharing)

Note that the new rule (6-DropLowest) does not improves rankings overall when compared to doing nothing at all (0-LosingScore), and performs worse than all other TBP proposals tested (except 5-HighestScore, which made things far worse, but was tested for comparison).
