---
title: "Harder Workouts Ending Within 4 Hours of Bedtime Went With Later, Shorter Sleep in 14,689 Wearable Users"
paper_title: "Dose-response relationship between evening exercise and sleep"
seo_title: "Evening Exercise and Sleep: How Late Is Too Late?"
date: 2026-08-12
theme: [sleep]
doi: 10.1038/s41467-025-58271-x
paper:
  authors: ["Leota, J.", "Presby, D. M.", "Le, F.", "Czeisler, M. É.", "Mascaro, L.", "Capodilupo, E. R.", "Wiley, J. F.", "Drummond, S. P. A.", "Rajaratnam, S. M. W.", "Facer-Childs, E. R."]
  journal: "Nature Communications"
  year: 2025
  volume: "16"
  issue: "1"
  pages: "3297"
meta_description: "In a year of wearable data from 14,689 active adults, harder workouts ending within 4 hours of bedtime went with later, shorter sleep."
snippet: "Does a hard evening workout cost you sleep? Josh Leota and colleagues analyzed a year of data from 14,689 active WHOOP wearers. Workouts ending 6 or more hours before usual bedtime made little difference, but later, harder ones were linked to later, shorter sleep: a maximal session ending 2 hours before bed went with sleep 40 minutes later and 31 minutes shorter than rest nights. The design is observational, and two authors worked for WHOOP."
citation: "Leota, J., Presby, D. M., Le, F., Czeisler, M. É., Mascaro, L., Capodilupo, E. R., Wiley, J. F., Drummond, S. P. A., Rajaratnam, S. M. W., & Facer-Childs, E. R. (2025). Dose-response relationship between evening exercise and sleep. *Nature Communications*, 16(1), 3297. [10.1038/s41467-025-58271-x](https://doi.org/10.1038/s41467-025-58271-x)"
study:
  type: "Observational study"
  design: "Retrospective cohort study of one year of data from a wrist-worn consumer wearable (WHOOP), comparing each night's sleep with when that day's exercise ended and how hard it was, using generalized additive mixed models"
  participants: "14,689 physically active WHOOP subscribers (74% men, average age 38) who wore the device at least 350 days between September 2021 and August 2022 and logged at least 50 workouts in the evening window; 4,084,354 person-nights and about 1.8 million workouts"
  method: "No intervention: people exercised as they chose. Each workout's end was timed relative to the person's usual bedtime for that month, on weekdays or weekends (and, in a second analysis, that night's actual sleep onset), and its strain was scored from minutes spent in each heart-rate zone, grouped as light, moderate, high or maximal"
  measures: "Device-estimated sleep onset, total sleep time and sleep quality (share of the sleep period not spent awake), plus overnight resting heart rate and heart rate variability, compared with nights without exercise"
  limitations: "Observational, so it can't show that the exercise caused the sleep changes; possible confounders such as bright light exposure couldn't be controlled for; sleep was estimated by a consumer device rather than polysomnography, and the device couldn't tell when people started trying to sleep; strain was based on heart rate, which may underrate strength training; only active adults who wore the device almost every day, mostly men; despite the abstract's 4-hour cutoff, maximal sessions ending 4 hours before bed still went with sleep about 12 minutes later and 10 minutes shorter; no specific funding, but two authors were WHOOP employees and the data came from WHOOP."
---
## Background Information

Exercise is widely recommended for good sleep, and Josh Leota, Elise Facer-Childs and colleagues at Monash University open their paper by calling the relationship between the two "symbiotic and complex." Exercise is thought to help sleep through its effects on body temperature, mood, energy use and the body clock. But a hard session close to bedtime may keep the body in an aroused state, with a raised heart rate and faster breathing, which is why sleep advice has long told people to avoid strenuous exercise in the hours before bed.

The authors point out that recent :term[meta-analyses]{id="meta_analysis"} have challenged that advice: evening exercise in general, and high-intensity evening exercise in particular, wasn't linked to shorter or worse sleep. Studies had looked at evening exercise intensity or duration on its own, and the authors note that most past studies tested only lower-strain sessions. What nobody had examined, they argue, is the combination of the two, which they call exercise strain: a long, hard evening session is metabolically demanding and may leave too little time to recover before bed. After exercise, the :term[autonomic nervous system]{id="autonomic_nervous_system" case="lower"} has to shift back from its "fight or flight" sympathetic mode to its "rest and digest" parasympathetic mode, and harder sessions slow that return. Since healthy sleep goes with rising parasympathetic activity, the authors asked whether strenuous exercise near bedtime might delay or disturb sleep.

To find out, the Monash team, working with two data scientists from the wearable company WHOOP, analyzed a year of round-the-clock data from nearly 15,000 people who wore the company's wrist device. They predicted that the later and harder a workout was, the more it would delay and shorten sleep, and the more it would raise heart rate and lower :term[heart rate variability]{id="heart_rate_variability" case="lower"} overnight.

## What They Did

This was a retrospective :term[cohort study]{id="cohort_study" case="lower"}: nobody was assigned to exercise at any particular time. The team used data that WHOOP subscribers had already collected between September 1, 2021 and August 31, 2022, from people who had agreed when they registered that their de-identified data could be used for research. To be included, people had to:

- be 18 or older;
- wear the device on at least 350 days of the year;
- log at least 50 workouts that ended between 10 hours before and 2 hours after their usual bedtime, roughly one a week or more, so that each person's own nights could be compared across different workout times and intensities.

That left 14,689 people and 4,084,354 person-nights. Participants were 38 years old on average (only 2% were 64 or older), 74% were men, and they logged an average of 123 workouts in the analysis window, lasting about 68 minutes each. The researchers didn't have location data. About a quarter of the users considered (5,311) didn't meet the criteria; they were on average slightly older and heavier, with a higher resting heart rate and lower heart rate variability.

The WHOOP strap (versions 3.0 and 4.0) records heart rate continuously, along with motion from an :term{id="accelerometer"} and gyroscope. The authors cite validation studies in which it showed 99% agreement with an electrocardiogram on heart rate and 86–89% agreement with :term{id="polysomnography"}, the lab standard, on telling sleep from wake.

**Timing.** Because people go to bed at very different times, "evening" was defined individually. For each person, the team calculated their usual sleep onset for that calendar month, separately for weekdays and weekends, and timed the end of each workout relative to it. A second analysis timed workouts relative to when the person actually fell asleep that night.

**Strain.** Workouts were logged in the app or detected automatically and confirmed by the user; sessions within an hour of each other were merged, and anything under a minute was dropped, as were yoga, stretching, meditation and massage. Each workout's strain was scored from the minutes spent in each of five heart-rate zones, defined as percentages of :term[maximum heart rate]{id="maximum_heart_rate" case="lower"}: minutes in zone 1 (50–60%) counted once, minutes in zone 2 (60–70%) twice, and so on up to zone 5 (90–100%). The scores were grouped into four levels, with the paper's examples:

- **Light** (46.5% of workouts): a brisk walk or slow jog, such as 30 minutes at 65% of maximum heart rate;
- **Moderate** (35.8%): a gym class or a 5-mile run, such as 45 minutes at 85%;
- **High** (15.3%): hockey training or a 10-mile run, such as 90 minutes at 85%;
- **Maximal** (2.4%): a hockey match or a half marathon, such as 120 minutes at 85%.

The authors note that this score is not the same as the "Strain" score shown in the WHOOP app.

**Outcomes.** The device estimated when people fell asleep, how long they slept and their sleep quality, defined as the share of the sleep period (from falling asleep to final waking) not spent awake, which falls as :term[wake after sleep onset]{id="wake_after_sleep_onset" case="lower"} rises. It also recorded overnight :term[resting heart rate]{id="resting_heart_rate" case="lower"} and heart rate variability (measured as RMSSD, a standard index of beat-to-beat variation), averaged across the night with extra weight on :term[slow-wave sleep]{id="slow_wave_sleep" case="lower"}.

**Analysis.** The team used generalized additive mixed models, a method that lets the relationship between workout timing and sleep take any curved shape rather than forcing a straight line, with a separate curve for each strain level. The models adjusted for weekday versus weekend, the previous night's value of the outcome, each person's general fitness (their average daily exercise strain), gender and age, and compared every combination of timing and strain with nights without exercise. Because the sample was so large, they used a stricter threshold for statistical significance, p < 0.005.

## One Big Result: The Later and Harder the Workout, the Later and Shorter the Sleep

On nights without exercise, people fell asleep at about 23:06 on average and slept 6.93 hours. Workouts that ended 6 or more hours before usual bedtime made almost no difference to that. But as workouts ended closer to bedtime, sleep started later and was shorter, and the harder the session, the bigger the shift. This is a :term[dose–response]{id="dose_response" case="lower"} pattern on both axes at once:

![Two line charts showing how sleep on nights with exercise differed from nights without, by how many hours before each person's usual bedtime the workout ended (10, 8, 6, 4 or 2 hours before, or at usual bedtime) and by its strain (light, moderate, high or maximal). Left: minutes later that sleep began. Right: minutes of sleep gained or lost. Workouts ending 6 or more hours before bedtime made almost no difference. From 4 hours before, harder sessions went with later and shorter sleep; a maximal session ending 2 hours before bedtime went with sleep starting 40 minutes later and lasting 31 minutes less, and one ending at usual bedtime with sleep starting 123 minutes later and lasting 79 minutes less. Workouts ending 2 hours after usual bedtime (not shown) went with sleep starting 212 to 283 minutes later. Values are estimates from the authors' statistical models. Drawn from the values in Tables S7 and S8 of Leota et al., 2025.](/assets/article_images/hard-evening-workouts-delay-sleep/sleep-onset-duration-by-timing-strain.jpg)

Compared with nights without exercise:

- **Ending 6 to 10 hours before bedtime:** sleep onset shifted by less than 10 minutes for any strain level, and sleep duration by less than 9 minutes. At 6 hours, every strain level was within 3 minutes on sleep onset and 1 minute on duration.
- **Ending 4 hours before bedtime:** light workouts went with falling asleep about 6 minutes *earlier*. Maximal workouts went with falling asleep 12 minutes later and sleeping 10 minutes less.
- **Ending 2 hours before bedtime:** a light workout went with sleep starting 4 minutes later and lasting 8 minutes less; a maximal one with sleep starting 40 minutes later and lasting 31 minutes less.
- **Ending at usual bedtime:** sleep started 59 minutes later after a light workout and 123 minutes later after a maximal one, and was 38 and 79 minutes shorter.

The authors summarize the practical difference as a choice between a light and a maximal session ending at the same time. For a workout ending 2 hours before usual bedtime, choosing the maximal session went with falling asleep 36.0 minutes later and sleeping 22.2 minutes (5.4%) less. For one ending 2 hours *after* usual bedtime, the gaps grew to 80.0 minutes later and 42.6 minutes (13.9%) less sleep.

The paper's headline advice is to finish exercising at least 4 hours before sleep, and the abstract states that cutoff more firmly than the tables do:

> Regardless of strain, exercise bouts ending ≥4 hours before sleep onset are not associated with changes in sleep.

For light, moderate and high strain, the differences at 4 hours were indeed small, 6 minutes or less. But in the supplementary tables, maximal sessions ending 4 hours before usual bedtime still went with sleep starting about 12 minutes later and lasting about 10 minutes less, and the paper marks both differences as statistically significant. By 6 hours, every strain level was within 3 minutes of rest nights on both measures. These are small amounts of sleep either way, and maximal sessions made up only 2.4% of workouts, but for the hardest sessions the 4-hour cutoff is less clear-cut in these data than the abstract suggests.

## Miscellaneous Interesting Takeaways

### Heart Rate Stayed Higher After Every Workout

The overnight heart measures followed the same pattern, and they moved even when sleep timing didn't. Every level of exercise went with a slightly higher resting heart rate and lower heart rate variability through the night than rest days did, whenever it ended. When it ended 6 to 10 hours before bed, the drop in heart rate variability was small (1.56 to 4.52 units for workouts ending 10 hours before, depending on strain), which the authors describe as minimal. Closer to bedtime, the gap widened. Choosing a maximal session over a light one went with a 3.9 beats per minute (6.8%) higher overnight heart rate and an 8.3-unit (14.1%) lower heart rate variability if it ended 2 hours before usual bedtime, and 9.4 beats per minute (15.0%) and 14.6 units (32.6%) if it ended 2 hours after. The authors read this as slower recovery of the parasympathetic system after harder, later sessions, and suggest it is how evening exercise might disturb sleep, though the study shows the two together rather than one causing the other.

### Hard Sessions Earlier in the Day Went With Slightly Earlier, Longer Sleep

The pattern reversed for workouts that ended well before bedtime. Maximal sessions ending 10 hours before usual bedtime went with falling asleep 9 minutes earlier and sleeping 8.5 minutes longer than rest nights, and high-strain sessions with a similar, smaller shift. The authors describe exercise strain as "positively correlated with sleep duration" when exercise ended 6 or more hours before bed. One exception: sleep quality was slightly lower after harder sessions even when they ended 8 hours before bed, though by less than half a percentage point.

### Sleep Quality Barely Moved Until Bedtime

Sleep quality was high on rest nights, with 88.64% of the sleep period spent asleep, and it changed very little except after the latest workouts. Choosing a maximal over a light session ending 2 hours before bedtime went with a drop of 0.87 percentage points; the drop grew to 5.6 points for sessions ending 2 hours after usual bedtime. In plain terms, late hard workouts in these data mostly pushed sleep later and made it shorter, rather than making it much more broken.

### What "Strain" Captures, and Who Was Studied

The strain score rewards both how hard and how long someone exercised, so a long session at moderate effort can count as high strain. The authors argue that this matters because some current sleep advice, which they cite as saying moderate exercise ending at least 90 minutes before bed won't disrupt sleep, doesn't say how long that exercise can last. But because the score is built from heart rate, it may miss some kinds of hard work. The authors say so directly:

> The summated-heart-rate-zones score (SHRZS) method for quantifying exercise strain may underestimate the relative metabolic strain of strength training that involves very brief durations of high-effort movements.

The paper's own examples of each strain level (walks, runs, gym classes, hockey) are mostly endurance and team sports, so these results say most about that kind of training. The sample is also specific: adults active enough to log at least one evening-window workout a week and committed enough to wear a fitness tracker on at least 350 days of the year, three-quarters of them men. In exploratory analyses, shown only as figures, the patterns didn't differ by gender, age or :term{id="bmi"} status. The authors predict that the link would be even stronger in less active people, whose autonomic nervous system typically recovers more slowly after exercise, but this study couldn't test that.

### What a Wearable and an Observational Design Can't Show

Two limits stand out. First, the device couldn't tell when people started trying to sleep, only when it judged them to be asleep, so the study can't say whether late, hard exercise made people take longer to drop off (:term[sleep onset latency]{id="sleep_onset_latency" case="lower"}) or simply led them to go to bed later. Second, because people chose when and how hard to exercise, the study can't show that the exercise itself caused the later, shorter sleep. The authors note that evening exercise can come with things that affect sleep in their own right, such as caffeine, food and alcohol before or after the workout and bright light in gyms or at competitions, and acknowledge that they couldn't control for confounders such as bright light exposure. They argue that the consistent dose–response pattern gives some confidence, and that light exposure likely doesn't rise with exercise strain, but :term{id="confounding"} can't be ruled out in a design like this. A check that excluded the week after each daylight saving clock change didn't change the results.

### Who Ran and Funded the Study

The paper reports no specific funding for the work. Two of the ten authors, Emily Capodilupo and David Presby, work in WHOOP's Department of Data Science and Research and, according to the author contributions, acquired the data. The competing-interests statement reads:

> E.R.C. and D.M.P. are affiliated with the commercial company WHOOP, Inc. which provided support in the form of salaries but did not otherwise play a role in the study design, data collection or analysis, decision to publish, or preparation of the manuscript.

The other authors declare no competing interests. The dataset sits in WHOOP's proprietary repository and is available only by application to the company, though the analysis code is public. The study followed the STROBE reporting guidelines for observational research and was approved by Monash University's ethics committee.

## Final Reflection

This is a very large study of a question usually tested in small lab studies; the authors note that earlier studies of evening exercise and sleep averaged 12 participants each. With a year of near-continuous data from nearly 15,000 active adults, it found a consistent pattern: workouts ending well before bedtime made little difference to sleep, but the later and harder the workout, the later sleep began, the shorter it was and the higher overnight heart rate stayed. Light exercise ending a few hours before bed showed little sign of harm, which fits the earlier meta-analyses the authors set out to extend.

It is observational, though, so it shows what happened on nights after late, hard workouts, not what would happen if the same person moved a session earlier. Sleep was estimated by a consumer device, the people studied were dedicated, mostly male wearable users, and the amounts involved before bedtime were modest: a maximal session ending 2 hours before bed went with about half an hour less sleep than a rest night, and a light one with about 8 minutes less.

Other studies on this site look at the same link from different angles. A [lab trial of evening caffeine](/evening-caffeine-dose-and-sleep/) found that a 400 mg dose cut deep sleep even when taken 12 hours before bed, another case of what happens in the hours before bed mattering for sleep, and a [meta-analysis of sleep loss and exercise](/sleep-loss-hurts-exercise-performance/) found that one short night cut next-day performance by about 7.6%, which is why lost sleep matters to people who train. The authors' practical suggestion is to finish exercising four or more hours before sleep where possible, and to choose lighter sessions when a workout has to come later. For future research, they call for studies that measure how long people take to fall asleep, test different kinds of evening strength training, account for light exposure and include less active people.
