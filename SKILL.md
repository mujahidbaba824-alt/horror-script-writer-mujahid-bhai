---
name: horror-script-writer-mujahid-bhai
description: Horror Script Writer Mujahid Bhai. Writes a ready-to-record narration script of exactly 2 first-person horror stories per video for the user's faceless scary-stories channel, using the story flow, plain spoken wording, slow escalation and closings measured in Mr. Nightmare's videos. First asks 3 short questions (how many minutes, what theme, where the stories come from). Use whenever the user wants a horror or scary story script, says "horror script likho", "do story wali script", "Mr Nightmare jaisi script", "scary story banao", "ہارر اسکرپٹ", "हॉरर स्क्रिप्ट" and has no story of their own yet, even without naming the skill. If the user already has the stories and gives them, use horror-story-script-skill instead. Not for FBI, spy or crime documentaries (use script-writer-skill-mujahid-ali-fbi) and not for stickman zombie stories.
---

# Horror Script Writer (2 stories per video)

Reply to the user in Urdu script. Write the script in English unless they ask for another language.

## Step 1: Ask first

Before writing, ask these three in one go with AskUserQuestion, in Urdu. Skip any the user has already answered.

1. **Length:** how many minutes is the whole video? (10 / 15 / 20 / 25)
2. **Theme:** what place or situation do both stories share? (night shift, deep woods, new home, road at night, or their own)
3. **Source:** where do the stories come from?
   - a story they paste, with the writer's permission
   - a real reported event, to be researched
   - an original story, written as fiction

Do not ask how many stories: it is always **2**, the user's decision. Mr. Nightmare usually has 3; two gives each story more room.

The source decides the label. "TRUE" goes in a title or intro only for a permitted first-hand account or a documented event. An original story is presented as fiction, because a false "true story" breaks viewer trust and breaks the channel if it is found out. If a pasted story has no permission, say so and offer to write an original on the same fear instead.

## Step 2: Set the word budget

Total words = minutes x 190. Mr. Nightmare speaks at about 200 words a minute, which is fast; if the user knows the speed of their own voice, use that number.

| Video | Total | Story 1 | Story 2 |
|---|---|---|---|
| 10 min | 1,900 | 850 | 1,050 |
| 15 min | 2,850 | 1,300 | 1,550 |
| 20 min | 3,800 | 1,700 | 2,100 |
| 25 min | 4,750 | 2,150 | 2,600 |

Story 2 is longer and stronger, so the video climbs. Story 1 must still be strong: it decides whether people stay. If the material cannot fill the length honestly, tell the user and suggest a shorter video. Padding is what makes people leave.

## Step 3: Plan both stories

Read `references/story-style.md`. Then fill this for each story and show it to the user in short form before writing:

narrator (age, job, way of talking) | normal place | first odd thing | the excuse | how it comes back closer (2-3 times) | the personal proof | face to face | way out | what stays unanswered | last image

Make the two stories differ in narrator, kind of threat and type of ending. Two similar voices in one video is the clearest sign of a machine-written script.

For a real event, research it, keep a fact list with a link for each fact, and tell it in the third person or from documented words. Never invent a first-person victim. Do not change facts to raise the tension.

## Step 4: Write

Follow the beat map in `references/story-style.md`. The parts that matter most:

- Start inside the story. No greeting, no "in this video", no channel intro.
- Plain everyday words. The situation is scary, not the vocabulary.
- One new piece of information every few sentences, and each return of the threat is closer or more personal than the last.
- End each story on a thought or image, not on a lesson.
- After story 2, add a short spoken closing under `## Closing` that invites viewers to send their true stories, with the email in the description (see `references/story-requests.md`).

Use the structure and method only. Never reuse sentences, characters or plots from Mr. Nightmare or any other channel.

## Step 5: Check

Save the script as `script.md` in this form, then run the checker:

```
# Title
## Story 1
narration...
## Story 2
narration...
## Closing
narration...
```

`python "<this skill's folder>/scripts/check_script.py" script.md --minutes 20`

It checks story count, length, sentence length, hard words and whether the fear rises. The numbers are guides taken from real videos: fix a warning when it points at a real weakness, and do not bend a good sentence to satisfy it. Then read it once as a listener and cut anything that would make you skip.

## Step 6: Deliver

Give the user the script file, plus in Urdu: total words and minutes, one line on each story, the label (true account / documented event / fiction), and sources or writer credit if there are any. Keep stage directions out of the narration, so it can go straight to voiceover.

Also give a short video description and a pinned comment that ask viewers to send their own stories. Take the text from `references/story-requests.md`, and follow its last section when the user brings a story that a viewer sent. Viewer stories are what lets this channel stop depending on Reddit and news.
