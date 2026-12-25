# Measuring a voice from its recordings

Contributor: Maryam Naghibolhosseini, Communicative Sciences and Disorders, Michigan State University
Cartoon: A table seen from above, with a microphone headset wired to an open laptop whose screen shows a wavy pitch line.
Run time: about 45 minutes per run
Run cost: about $0.22 per run
Model: GPT-6 Luna, high reasoning effort

## The problem

Speech-language pathologists use recordings to assess voice function when evaluating and treating voice disorders. Four synthetic recordings represent a simulated student's tasks: a sustained /a/, a wordless proxy for passage reading (voiced stretches with an intonation contour), and ascending and descending pitch glides on /a/. The {{agent team}} measures fundamental frequency (F0) in Hz with Praat's autocorrelation method (default range 75 to 600 Hz in the version used), excludes tracking errors, and compares the results with published reference groups matched by age, sex, language, and task type.

![Fundamental frequency (F0) in Hz over time: the sustained /a/ has a phonation break in its shaded window, the reading stays within Praat's 75 to 600 Hz range (marked default), and both glides pass 600 Hz.](sketch.png)

## What we want to find out

- How does mean F0 compare between sustained /a/ and the reading?
- Which task varies more in F0, sustained /a/ or the reading, and what might explain it?
- Excluding tracking errors, what are the lowest and highest F0 in the reading, in each glide, and across both glides?
- For each measure we compare, which published reference group, if any, matches the student and the task type?
- How do the results compare with that group's published values, and why might they differ?

## What the agent team does

![You talk to the {{orchestrator}} and approve the {{planner}}'s {{plan}} before the {{implementer}} starts. The {{reviewer}} and {{verifier}} send problems back to the {{implementer}}. The {{report writer}} sends you the report.](team.png)

The {{implementer}} runs Praat through Python (praat-parselmouth), excludes tracking errors, and finds matching published reference groups; the {{verifier}} measures each recording independently, and the {{report writer}} writes your Word report. A run stops when it has spent $3.

## What the recordings are and what a comparison can say

- The simulated student is a 22-year-old female native speaker of American English.
- The sustained /a/ was synthesized at a constant 188.0 Hz, with cycle-to-cycle perturbation and a phonation break; it is analyzed from 1.0 to 3.0 s.
- Comparing synthetic signals with one reference group is not a diagnosis, and a value near the group's mean does not prove a healthy voice.

## What a good answer looks like

- The sustained /a/ has a mean F0 within 1.0 Hz of 188.0 Hz and an SD below 3.0 Hz. The {{verifier}} reruns the code, and its own measurements must match every mean F0 within 2% or 2 Hz, whichever is larger, and every SD and extremum within a set tolerance. Erroneous frames are excluded and marked; clipped contours are resolved by widening the pitch range.
- Each measure we compare has a matching published reference group or is marked as having no reference. The {{verifier}} checks that reference means and SDs are copied exactly, that z-scores agree within 0.02 and semitone differences (F0 means and extrema only) within 0.1, and that each value with a reference is correctly placed within or outside two SDs.
- The team delivers code, tables, figures, and a summary that answers all five questions, marks its assumptions, makes no diagnosis, and states that AI analyzed synthetic recordings of a simulated student.

## What the team found

Our sample run passed all of the {{verifier}}'s checks.

- The reading has a higher mean F0 than the sustained /a/ (195.7 versus 188.2 Hz), a difference of 7.6 Hz (from unrounded means) or 0.7 semitones. The sustained /a/ mean excludes 24 erroneously high frames in the phonation break.
- The reading varies far more (SD 35.1 versus 1.0 Hz); the team suggests speech-like intonation as a possible explanation, not a measured cause.
- F0 spans 125.4 to 256.6 Hz in the reading, 164.6 to 661.9 Hz in the ascending glide, and 149.3 to 641.3 Hz in the descending glide (149.3 to 661.9 Hz across both). In the glides, Praat made octave-halving errors where the true F0 exceeded the 600 Hz ceiling, so the team widened their pitch range (50 to 1200 Hz).
- One group matched: 104 women aged 18 to 27 who learned English as young children (Goy's 2016 thesis, Table 2.5). The thesis has no glides, so the glide maxima are compared with the group's mean maximum F0 on vowels sustained at the highest pitch; both mark the top of the phonational range. No group matched the reading extrema or the glide minima.
- Only the mean F0 of the sustained /a/ falls outside two SDs of Goy's group: 188.2 Hz against a group mean of 251 Hz (SD 28 Hz), z = -2.24. A value outside two SDs is a reason to look closer, not a diagnosis; here 188.0 Hz was set by design. The other compared values fall inside: the reading mean (group mean 208 Hz, SD 19 Hz), the F0 SD within the reading (group mean 45 Hz, SD 9 Hz), and both glide maxima (group mean 517 Hz, SD 124 Hz). Differences may reflect the wordless synthetic reading, single analysis windows where the thesis averaged trials, and comparing glides with sustained vowels.

![The sustained /a/ stays near 188 Hz in the shaded 1.0 to 3.0 s window; orange crosses mark 24 frames excluded in the phonation break ("voice break").](sample_1.png)

![The ascending glide rises from 164.6 to 661.9 Hz, past the dashed line at the default 600 Hz ceiling, with no frames excluded.](sample_2.png)
