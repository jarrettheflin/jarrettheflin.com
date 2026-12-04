---
title: immune.fit
blurb: Pacing for athletes with autoimmune conditions
year: 2026
role: Builder
tags: [AI, Health, Builder]

# immune.fit's own homepage hero, captured from the site at 1280×720 with the
# body copy and buttons hidden: the eyebrow, the headline and the phone mock,
# in the site's own fonts and sizes. Doubles as the project page's lead image.
thumbnail: ../../assets/work/immune-fit.png

# The marketing homepage.
link: https://www.immune.fit/

featured: false
order: 6
draft: false
---

immune.fit is a free web app that helps athletes with autoimmune and chronic
conditions train enough to get stronger without setting off a flare. I built it
around my own experience with ankylosing spondylitis (AS), a form of spinal
arthritis. After my diagnosis, doctors told me I would never run again, and I
believed them for three years. Through conversations with hundreds of other AS
patients, and by tracking what actually moved my symptoms, I learned how and when
to train. These days I'm back on the road bike, rowing, and even running up to
five miles a day.

The app brings together two kinds of data that usually live apart. Users log
symptoms, energy, medications, and how hard a workout felt in a quick check-in by
voice or text. Their devices fill in sleep, resting heart rate, HRV, steps, and
workouts from Apple Health, Garmin, Oura, and Whoop. I sync those through my own
instance of Open Wearables, an open-source health-data API, so users can see how
they felt next to what their bodies were doing.

Getting four devices to agree took most of the engineering. A first sync can send
hundreds of updates a minute, so the app verifies each one and folds it into a
single pending sync per person for a background job to work through, with a daily
catch-up for anything that slipped. Every reading is filed under the day it
happened in the user's own time zone. When two devices report the same metric, a
set preference order picks one so nothing counts twice, and a nightly summary wins
over an all-day average.

The check-in replaces rigid symptom checklists with a conversation. The companion
runs on Claude, with Deepgram handling speech so voice mode works hands-free.
Before it replies, it reads a summary of the user's last seven days, including
symptoms, energy, activity, medications, and device metrics like HRV and sleep
score. It asks one question at a time, keeps its answers short, and stays out of
medical advice, pointing users to 911 or 988 when they need more help.
