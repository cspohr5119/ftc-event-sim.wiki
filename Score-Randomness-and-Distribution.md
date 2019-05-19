## Looking at actual data
To see how scores varied from OPR (or PPM in the simulator), I ran 2019 Detroit Edison (TOA key 1819-CMP-DET1) with [actual schedules and scores](https://github.com/cspohr5119/ftc-event-sim/blob/master/SupportingData/RandomDistribution/TestRandomDistributionActual.xml).  I set it up to output just the [match scores](https://github.com/cspohr5119/ftc-event-sim/blob/master/SupportingData/RandomDistribution/ScoresActual.txt), which will give me the the Score - PPM value for each match.  This is difference between expected score and actual score.  I've included penalties in the PPM value, so penalties are captured in the expected score, since they will also appear in the actual score.  I'm really just looking for how actuals deviate from expected here.

I then copied the match results into a [Google sheet here](https://docs.google.com/spreadsheets/d/10v-iyiovD78ubIw6-352yQK-EXJOBg3iRY9TOflkS2s/edit?usp=sharing), and added a %Err column to reduce the deviation to a % of expected score.  Selecting just the %Err column, I crated a histogram to see how %Err distributed across all matches.

![2019 Detroit Edison Actual Scores % diff from PPM](https://github.com/cspohr5119/ftc-event-sim/blob/master/SupportingData/RandomDistribution/HistogramActual.PNG?raw=true)

Looking at the shape of the histogram, it didn't seem bell-shaped.  I checked through all the [supported random distributions in supported by Math.NET Numerics](https://numerics.mathdotnet.com/Probability.html), which is the open source math library I'm using for OPR calculations, so I had some options.  Fortunately, [Laplace distribution](https://en.wikipedia.org/wiki/Laplace_distribution) had a very similar shape, so there was a path forward.

## Modelling the random score generator
This was a lot of trial and error.  I set up a new [options file](https://github.com/cspohr5119/ftc-event-sim/blob/master/SupportingData/RandomDistribution/TestRandomDistributionRandom.xml) to run the same 2019 Detroit Edison event, using the actual schedule, but generating scores randomly.  I experimented in the code with different distribution models including Normal, Cauchy, and Laplace.  Laplace was the most promising.

I exposed some new parameters in the options and started tweaking values and copying results into a new tab on the Google sheet.  I ended up here:

![Detroit Edison 2019 actual schedule with random scores](https://github.com/cspohr5119/ftc-event-sim/blob/master/SupportingData/RandomDistribution/HistogramRandom.PNG?raw=true)

This is showing how randomly generated scores are deviating from PPM's when randomly varying the scores with a Laplace distribution.

## The skew
A typical Laplace distribution will have a peak in the exact center of the distribution with tails of equal size and shape on the left and right.  I could see from the histogram of actual scores that the tail on the left was quite a bit longer.

To deal with this, I added a 'skew' option.  In the course of generating numbers, I reduce the the value returned by Laplace to a number between 0 and 1.  From there, we can skew it to the right or left by raising it to a power.  When you do this to a number between 0 and 1, the result is still a number between 0 and 1, but a little more or a little less, depending on the exponent.  By experimentation, I found that raising the number to a power of 0.8, I got just the right amount of skew.

## Final note
I've set these as default values for the score randomness in all of the provided sample options files.  Your mileage may vary.  The values I used model actual results from the 2019 Detroit Edison qualifiers.  Different events may show different shapes and ranges.  The event I used had 180 matches, so it is a decent sample size.  I hope that it will fit your needs in most cases.