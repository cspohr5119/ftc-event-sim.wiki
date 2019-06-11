# On Improving Ranking in FTC
Author: Chuck Spohr<br/>
5119 Baryons Mentor<br/>
chuckspohr@gmail.com

Full paper: [On Improving FTC Ranking](https://github.com/cspohr5119/ftc-event-sim/raw/master/SupportingData/PDF/On%20Improving%20Ranking%20in%20FTC.pdf) (pdf)

## Executive Summary
In this paper, I explore how different systems for calculating TBP and RP affect tournament rankings after qualifying rounds. I will also examine the effects of Swiss-system scheduling, along with a modification to the Swiss system for FTC specifically.

### Definitions

**FTC** - First Tech Challenge, a program under the FIRST umbrella, founded to promote STEM
	education through robotics mentorships and competitions at the middle and high school
        levels.

**RP** - Ranking Points.  2 points earned for a win, 1 for a tie, 0 for a loss.

**TBP**	- Tie Breaker Points.  Points earned at the end of a match equal to the pre-penalty score 
        of the losing alliance.

**Rank** - The “place” a team is in.  Determined by sorting teams by RP, then TBP.  A rank of 1
        means the team is in first place with the most RP and the highest TBP of those teams of
        equal RP.

### Methodology
A number of modifications suggested by the FTC community are tested by means of a simulator capable of re-running a tournament under different rules and schedules.  The simulator reports outcomes and statistics which are then tabulated in Google Sheets, charted, and compared.

### Results
The best option for changing TBP alone is to use the alliance’s own score (as opposed to the losing alliance’s score), but improvements are marginal at best, at about 15%.

Changing RP to the alliance’s own score is much more effective, and it doesn’t hurt much to add a win bonus.  Improvements measured at 31% - 41%, depending on the implementation.

Further improvements come with Swiss-system scheduling. Combined with TBP improvements, we can achieve a noticeable improvement to rankings, at 45% - 55%, depending on the implementation.

## Sample Charts
The following charts demonstrate the improved correlation between ranking order and OPR values for the best models tested.  The first chart is actual results from Detroit Edison 2019, and the latter charts are the same event simulated with TBP, RP, and scheduling changes.

![Detroit Edison 2019 Actual OPR vs Rank](https://github.com/cspohr5119/ftc-event-sim/blob/master/SupportingData/Images/Detroit%20Edison%202019%20Actual%20OPR%20vs%20Rank.png)

![Detroit Edison 2019 TBP OwnScore OPR vs Rank](https://github.com/cspohr5119/ftc-event-sim/blob/master/SupportingData/Images/Detroit%20Edison%202019%20TBP%20OwnScore%20OPR%20vs%20Rank.png)

![Detroit Edison 2019 RP OwnScore OPR vs Rank](https://github.com/cspohr5119/ftc-event-sim/blob/master/SupportingData/Images/Detroit%20Edison%202019%20RP%20OwnScore%20OPR%20vs%20Rank.png)

![Detroit Edison 2019 Straight Swiss Scheduling OPR vs Rank](https://github.com/cspohr5119/ftc-event-sim/blob/master/SupportingData/Images/Detroit%20Edison%202019%20Straight%20Swiss%20Scheduling%20OPR%20vs%20Rank.png)

![Detroit Edison 2019 FTC-Modified Swiss Scheduling OPR vs Rank](https://github.com/cspohr5119/ftc-event-sim/blob/master/SupportingData/Images/Detroit%20Edison%202019%20FTC-Modified%20Swiss%20Scheduling%20OPR%20vs%20Rank.png)

Full paper: [On Improving FTC Ranking](https://github.com/cspohr5119/ftc-event-sim/raw/master/SupportingData/PDF/On%20Improving%20Ranking%20in%20FTC.pdf) (pdf)