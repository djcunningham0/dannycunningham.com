+++
title = "I'm Having Statistically Significant Bad Luck in Fantasy Football This Year"
subtitle = "You should not feel bad for me, but please allow me to complain"
date = 2026-11-28
tags = ["data analysis", "fantasy football", "statistics"]
draft = false
description = """
  My fantasy football team has had an exceptionally unlucky schedule.
  Of course, no one should care.
  But I'm going to write about it anyway—you can decide whether it's catharsis or copium.
"""
+++

<figure>
<img
    src="nobody_cares.jpg"
    style="max-width: min(400px, 100%)"
    alt="Blue meme illustration of a smiling man in a suit giving a thumbs up, captioned &quot;THIS JUST IN: NOBODY CARES ABOUT YOUR FANTASY FOOTBALL TEAM!&quot;"
>
</figure>

It's true: no one cares except me.
Nor should they.
But I'm going to write about my misfortune anyway, and I'll leave it to the reader to decide whether it's catharsis or copium.

My fantasy football team, the Mighty Wombats[^1], has been unlucky this year.
Tremendously unlucky.
_Statistically significantly_ unlucky.

To be clear, I'm not claiming bad luck due to injuries or draft picks that didn't work out[^2].
No, my bad luck has come in the way of scheduling.
We play in a head-to-head league: I'm matched up against one team each week, and whoever scores more points wins the matchup.
My opponents have happened to have uncharacteristically high-scoring weeks against me.

We're currently 11 weeks into the season and my team is in 6th place, fighting for a playoff spot[^3].
But by a lot of measures, I actually have the best team in the league (possibly one of the best in the _10-year history_ of our league), and should be comfortably in first place.

Let's analyze my bad luck in excessive detail.

## Expected win percentage

First, let's look at "all-play" records.
This is what a team's record would be if they played every other team every week.
It's mathematically equivalent to the expected value of a team's win percentage with a random schedule, so I'll call it **expected win percentage.**

Through 11 weeks, my team's all-play record is 92-29, a win percentage of 76%.
That's historically good within the context of our league:

<figure>
<img src="expected_win_pct_bar_chart.png" alt="Bar chart of the ten highest expected win percentages in the 10-year league history. The 2026 Mighty Wombats rank third at about 76%, but finished sixth, while seven of the other nine teams finished first.">
<figcaption>Final place in the regular season standings is shown in parentheses (current place through week 11 for 2026).</figcaption>
</figure>

As you can see, most (7 out of 10) of the top historical teams finished the regular season in first place.
That's because expected win percentage is very predictive of actual win percentage, as you can see from the scatterplot below.
The 2026 Mighty Wombats are a giant, honking outlier:

<figure>
<img src="actual_vs_expected.png" alt="Scatterplot of actual versus expected win percentage for every team since 2017, with a diagonal dashed line showing where actual equals expected. Points cluster around the line, but the 2026 Mighty Wombats sit far below it at roughly 76% expected and 45% actual, while two other 2026 teams sit well above it.">
</figure>

In contrast to my team's bad luck, two teams have been particularly lucky (the red outliers _above_ the line; more on them later).
Actually, I'd argue that **2026 has been the most unfair season in our league's history.**
There's a negative correlation between expected and actual win percentage for the first time in league history:

<figure>
<img src="expected_actual_correlation.png" alt="Bar chart of the Spearman rank correlation between expected and actual win percentage for each season from 2017 to 2026. Every prior season ranges from about 0.5 to 0.88, while 2026 is the only season with a negative correlation, near -0.23.">
</figure>

## Randomized schedule simulation

Expected win percentage doesn't tell the full story.
It's useful for identifying good vs. bad or lucky vs. unlucky teams, but it can't quite quantify _how_ lucky a team has been.
To do that, we'll use the following simulation procedure:

1. Randomly generate a valid head-to-head schedule[^4].
2. Calculate and record each team's record using that schedule (assuming the same weekly point totals each team scored during the _actual_ schedule).
3. Repeat many times (I simulated 100,000 random schedules).

Once we've done that, we can count how many times each team finishes with a given win total, or in a given place in the standings.
This procedure isn't perfect—for example, if they'd had a different record some teams might have made different mid-season decisions, leading to different weekly point totals—but it's the best we can do.

The results are very unfortunate for my Mighty Wombats:

<figure>
<img src="wins_distribution.png" alt="Histogram of the Mighty Wombats' win totals across 100,000 simulated random schedules. The distribution peaks at 8 and 9 wins, about 30% each, while the actual 5 wins is highlighted in red, with an annotation that P(wins <= 5) = 0.9%.">
</figure>

<figure>
<img src="place_distribution.png" alt="Histogram of the Mighty Wombats' final place across 100,000 simulated random schedules. About 78% of simulations put them in 1st place and the probability drops steeply from there; the actual 6th-place finish is highlighted in red, annotated P(equal or worse than 6th) = 1.0%.">
<figcaption>My team's actual win total and place are shown as red bars.</figcaption>
</figure>

It's highly likely that my team would have at least 8 wins, and it's actually more likely that I'd be 11-0 (2% chance) than my current record of 5-6 or worse (0.9% chance).
And there's nearly an 80% chance that my team would be in 1st place!

### Statistical significance

And here's where I'll claim _statistically significant_ bad luck.
We can justifiably interpret the \( P(\le \text{actual wins}) \) and \( P(\text{equal or worse than actual place}) \) probabilities as p-values: the probability of getting results at least as extreme as the observed results by random chance.
Using the common \( p < 0.05 \) significance level, **I've had statistically significant bad luck this season!**

Two teams have also had ~~egregiously~~ statistically significant _good_ luck:

- The 1st place team has a 9-2 record despite only a 0.6% chance of having that many wins and a 0.9% chance of being in 1st (and only 37% chance of being in playoff position)
- The 5th place team only has a 3.2% chance of being in playoff position and **a whopping 55% chance of being in _last_ place.** (That team has only outscored me in one week—guess which week I played them.)

### Multiple testing correction

_Now we're getting into the statistical weeds—feel free to skip this section._

A statistician would argue there's a [multiple testing](https://en.wikipedia.org/wiki/Multiple_comparisons_problem) effect here: if we check enough teams, someone is going to look lucky (or unlucky) just by random chance.
We should raise the bar (beyond just \( p < 0.05 \)) to account for that.

A simple correction like the [Bonferroni correction](https://en.wikipedia.org/wiki/Bonferroni_correction) would _not_ classify the observed results as statistically significant.
But Bonferroni is overly conservative here because results are negatively correlated—one team's win is another team's loss.

A more appropriate multiple testing correction here is the Westfall–Young min-p correction[^5].
It answers "how often would the (un)luckiest-looking team look this (un)lucky if schedules were purely random?"
Specifically, we add the following steps to the schedule simulation procedure:

1. For each team in each simulated schedule, compute the p-value of its simulated result against the distribution of that team's other simulated results (e.g., the fraction of simulations where `wins ≤ simulated wins`).
2. Record the smallest p-value in each simulated schedule.

Then, when we evaluate the actual schedule, we calculate each team's **adjusted p-value:** the fraction of simulated seasons where the (un)luckiest team looked at least as (un)lucky as this team.

After that correction, **my bad luck holds up as statistically significant[^6].**
I rest my case!

---

I feel a little bit better after getting that off my chest (but not as good as I'd feel if my team had the winning record it deserves).
I'll post an update at the end of the season to see whether my luck improves.

Lastly, I should note that I have no one to blame but myself.
I'm the commissioner of the league and I randomized the schedule before the season started.
So I can't even claim collusion.

[^1]: A [Backyard Baseball](https://backyardsportsleagues.fandom.com/wiki/Wombats) reference, of course.

[^2]: Although drafting AJ Brown in the 2nd round certainly hasn't helped.

[^3]: 12-team league, top 6 make the playoffs.

[^4]:
    In a valid schedule, every team plays each other team once, then repeats matchups in the same order.
    In a 12-team league, there are approximately 10<sup>25</sup> possible valid schedules.

[^5]: More precisely, the Westfall–Young single-step maxT (min-p) permutation procedure.

[^6]:
    Adjusted p-values are 0.045 and 0.031 for my win total and place, respectively.
    For what it's worth, the 1st place team still looks statistically significantly lucky after correction, but the 5th place team does not.
