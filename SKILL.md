---
name: ai-brief-video
description: Short AI-news / AIGC explainer video workflow with a fixed character: multi-platform research, source verification, first-frame face locking, frame-level verification before publishing.
---

# AI Brief Video Workflow

## Positioning
- AI news plus plain-language explanation, one strong point per 30–60s video.
- One fixed host character: same face, hairstyle and outfit every episode,
  reused from a master anchor image instead of regenerated.
- Write normal arm / hand / body proportions into every generation prompt.

## Pipeline
1. Research: browse multiple platforms thoroughly; bring concrete accounts,
   examples and numbers, not impressions.
2. Verify: check news against the original source; separate event date from
   disclosure date; do not exaggerate.
3. Draft first: title, hook, script and visual plan approved before any
   generation.
4. Generate: visuals match narration line by line; on-topic scenes only;
   subtitles as large bottom keywords changing every 2–4 seconds.
5. Voice first: record voiceover, measure duration, then set shot lengths;
   voiceover avoids lip-sync risk.
6. Assemble with explicit audio-track mapping so generated clip audio never
   leaks into the final mix.
7. Verify: sample frames for face, proportions and subtitles; transcribe
   audio to confirm the voice track. Fail = do not publish.
8. Publish with the platform AI-content label; review retention and comments.

## Character consistency: first-frame locking
- Anchor image → per-shot first-frame still → verify face → image-to-video.
  Never text-to-video for a recurring character.
- Reuse outfit / hairstyle wording verbatim in every prompt.
- Check seams by extracting frames; regenerate only the drifting shot.
- Approved shots become fixed reusable assets.

## Imitating a reference
- Watch the full reference, break down shots / dialogue / pacing / shot
  sizes, then reproduce. Never improvise before the breakdown is done.

## Guardrails
- No engagement farming, no rule evasion; stop on platform risk controls.
- Anything public-facing (posts, replies, follows) is reviewed before sending.
