# AI Brief Video Workflow

A practical, field-tested workflow for producing short AI-news / AIGC explainer
videos with a fixed on-screen character, built for solo creators.

## What this solves

AI video tools regenerate a character's face on every generation, so a
recurring host drifts from shot to shot. This workflow keeps one fixed
character stable across episodes and keeps the news content honest.

## Core method: first-frame locking

1. Keep one master anchor image of the character. Never regenerate the face
   from text alone.
2. For each shot, generate a still first frame from the anchor image and
   check the face before spending video credits.
3. Generate video image-to-video from that approved first frame, so the face
   is locked from frame one.
4. Reuse the outfit / hairstyle description verbatim in every prompt; do not
   paraphrase it between shots.
5. Extract frames at the seams and verify face, hands and subtitles. If a
   shot drifts, regenerate only that shot.
6. Shots that pass verification are saved as fixed reusable assets instead of
   being regenerated each episode.

## Episode pipeline

1. Research across multiple platforms; collect concrete examples and data,
   not impressions.
2. Verify news against the original source. Separate the event date from the
   disclosure date; never inflate a claim.
3. Draft title, hook, script and shot list first; generate only after the
   draft is approved.
4. Match visuals to narration line by line; keep scenes on-topic.
5. Record voiceover first, measure its duration, then set shot lengths.
   Prefer voiceover to avoid lip-sync risk.
6. Assemble with explicit audio-track mapping (generated clips carry their
   own audio; never let it leak into the final mix).
7. Verify before publishing: sample frames for face and proportions, check
   subtitles, transcribe the audio to confirm the voice track.
8. Publish with the platform's AI-generated content label, then review
   retention and comments for the next episode.

## Imitating a reference video

Watch the whole reference first. Break down shots, dialogue, pacing and shot
sizes, then reproduce that structure. Do not improvise a version before
finishing the breakdown.

## License

MIT (proposed — confirm before publishing).
