---
name: candid-realism-video-prompt
description: Write an AI video prompt (Happy Wan, Muse, Kling, Seedance, Veo) that looks like real phone footage instead of an ad - candid moment, off-camera filmer, named camera flaws, room sound, character sheet and product references.
---

# Candid realism video prompt

Don't ask the model for a beautiful shot. Describe a moment of real life, filmed by someone who was there. With the same model and settings, this alone moves a clip from "looks like an ad" to "wait, is this real?".

## The 6 rules

1. **Nobody performs for the camera.** No presenting a product to the lens. Capture a reaction to something happening (opening, tasting, discovering), not a demo.
2. **The camera has an operator.** Say who films (friend, partner, sibling), where they are, and that they stay off camera. "Shaky camera" means nothing to a model; name 2-3 specific mistakes: framing follows the person a beat late, one slightly misjudged zoom, autofocus hunts once when something moves toward the lens.
3. **Details are specific and worn.** Not "cozy room" or "realistic skin", but pilling fabric, chipped polish, loose strands from a clip, yesterday's mascara, redness around the nose. New and clean reads as fake.
4. **The background is alive.** Ordinary light (a ceiling lamp, a window), real mess, something moving or blinking. Add the line "Leave the background alive."
5. **The sound is the room's sound.** No music, no clean ad voice. List 3-4 specific room sounds, then two natural voices, the filmer's closer and louder, with hesitations and breaths and accurate lip sync. Let one line start on the tail of a laugh.
6. **A character sheet locks the face.** Characters described only in text drift toward an average, too-pretty face.

## Step 1: character sheet (image model, prompt enhancer OFF)

One image on a plain mid-grey backdrop: a head-and-shoulders portrait plus full-length front, profile and back views at the same scale.
- The outfit on the sheet is the outfit in the video.
- Describe the person the way you'd describe someone on the subway, not an influencer: exact age, moles, uneven brows, nose and jaw shape, skin redness, real hair. Avoid "beautiful" and "model".
- Make two and keep the one whose age reads right.

## Step 2: product references

- One photo per product state (closed, open, in hand) and one close-up for every small detail that must survive (label text, engraving, logo). Without the close-up, small details mutate mid-video.
- In the prompt, name each image and say what to keep: "Keep the bottle exactly as in @Image1."
- Mark the sheet as identity only: "same face, hair and clothes as @Image2 (ignore the grey backdrop and the several views, it is only her reference)". Otherwise the grey or a duplicate person can leak into the video.
- Use your platform's own reference syntax (@Image1, @image_1, Image 1...). Put a space after a tag if your app needs it to detect the reference.

## Step 3: the 10-block prompt, in this order

1. **Documentary opener** - an unguarded N seconds of real life; candid vertical phone footage someone filmed for their own camera roll; fly-on-the-wall documentary immediacy.
2. **Exact place and moment** - a city, a kind of home or place, a day of the week, a time of day, a month.
3. **Character** - name, age, "is the person in @ImageN", outfit, worn details.
4. **Who films** - who, from where, stays off camera, honest handheld, one misjudged zoom.
5. **Product** - every image named, each with "keep exactly as in @ImageN", and HOW it's physically handled (which hand, how it opens).
6. **Living set** - ordinary light, specific mess, "Leave the background alive."
7. **Camera flaws and no acting** - framing a fraction late, autofocus hunts once, no poses, no presenting to camera, no theatrical acting.
8. **Sound** - "Live sound:" plus 3-4 room sounds; two distinct voices, the filmer louder; no soundtrack or narration; each quoted line once, in order, casually; keep hesitations and breaths.
9. **Timing** - three blocks (for 15 s: 0-4 s, 4-9 s, 9-15 s). Each has one physical action and one short quoted line, often unfinished ("Wait..."). End on a spontaneous gesture: a shove, a laugh, the phone shakes.
10. **Ending** - they carry on as recording stops; natural motion, ordinary exposure; no slow motion, titles, subtitles, logos or camera interface.

Write the dialogue in your audience's language; the model speaks whatever is inside the quotes.

## Checks before sending

- Physical plausibility: spell out how each action really happens (which hand holds what, how a can or box opens, nothing passes through anything).
- One person on screen unless the scene needs more; the filmer is heard, not seen.
- The start of the story should make people want the end: the little scene (teasing, surprise, a funny line) is what keeps viewers watching, not the realism.

## Limits

- Small text (engravings, fine print) stays unreadable at video size. Give it its own close shot or add it in the edit.
- Results vary. Plan on 2-3 tries for a specific outcome.
- Footage this realistic can fool people. If it's an ad, say it's AI.

## Example (15 s, Spanish, a soda can)

> An unguarded fifteen seconds of real life. Candid vertical phone footage her younger brother films for his own camera roll, with the immediacy of a fly-on-the-wall documentary. A small apartment kitchen in Mexico City on a hot Saturday afternoon in May. Daniela, 24, is the woman in @Image2 : same face, eyes, skin, hair and faded light blue t-shirt (ignore the grey backdrop and the several views in @Image2 , it is only her reference). She leans on the counter, hair half up in a claw clip with strands falling out, chipped red nail polish. Her brother films her from the kitchen doorway and stays off camera. Honest handheld footage, one slightly misjudged zoom in.
> In her right hand: the soda can from @Image1 . Keep the can exactly as in @Image1 , label facing the lens most of the time. She opens it by hooking her index fingernail under the tab and pulling it up while her thumb holds the can.
> Window light and one bare ceiling bulb, a fruit bowl, a dish towel on the oven handle, a small fan turning on the fridge. Honest unretouched skin, flyaway hair catching the window light. Leave the background alive. Framing follows her a fraction late. Autofocus hunts once when she pushes the can toward the lens. No poses, no presenting to camera, no theatrical acting.
> Live sound: the fridge humming, the fan clicking, a street vendor outside, the hiss of the can opening. Intelligible Mexican Spanish, two natural voices, his closer and louder because he holds the phone, accurate lip sync, no soundtrack or narration. Each quoted line once, in order, casually. Keep the hesitations and breaths. Let one reply start on the tail of a laugh.
> 0-4 s: She turns the can in her hand, suspicious: « ¿Y esto qué es? » He answers, holding back a laugh: « Nomás pruébalo. »
> 4-9 s: She opens it, the can hisses, she sips and goes quiet, eyebrows up. « Espérate… »
> 9-15 s: A bigger sip, she laughs with her mouth closed, points the can at him: « ¿Por qué está tan bueno? No inventes… » then pushes the phone away and the picture shakes.
> They carry on as recording stops. Natural motion, ordinary exposure, no slow motion, titles, subtitles, logos or camera interface.
