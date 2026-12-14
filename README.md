# Short Video Automation

I built two workflows for vertical video. One turns a script into a narrated short. The other selects clips from a longer recording using its transcript.

## [Watch the 1990 Honda NSX short on YouTube ↗](https://www.youtube.com/shorts/cAa7b0g7oU0)

<a href="https://www.youtube.com/shorts/cAa7b0g7oU0"><img src="https://i.ytimg.com/vi/cAa7b0g7oU0/oar1.jpg" alt="1990 Honda NSX opening shot" width="31%"> <img src="https://i.ytimg.com/vi/cAa7b0g7oU0/oar2.jpg" alt="Side view of the NSX during the narration" width="31%"> <img src="https://i.ytimg.com/vi/cAa7b0g7oU0/oar3.jpg" alt="The NSX body sequence" width="31%"></a>

**Rölanti · 21.5 seconds · 1080 × 1920 · 30 fps** · [Project page](https://talhacaglar.github.io/projects/short-video/)

For this episode, I matched a Three.js wireframe to the camera angles of real car photos. The camera moves around the model between shots, then settles into the perspective of the next photo. I timed the transitions to the Gemini narration and checked the rendered video for playback, frame rate and audio levels.

## From script to video

![Topic or recording → Script or transcript → Review → Word timing → FFmpeg](media/flow.svg)

I built a shared interface for Gemini, Claude, OpenRouter and Claude Code CLI. A second model checks claims in generated scripts before I review them. For existing recordings, the model selects passages from the transcript. Word timestamps drive ASS subtitles and FFmpeg renders the final frames.

Keeping word timing separate lets me test caption rendering without another model call. Editorial review remains a manual step because model checks can miss unsupported claims.

## Checks

34 editorial checks and 2 assembly tests passed locally. These cover editing rules and assembly behavior. Factual accuracy still requires review.

The source code stays private. The published video credits the original photographers in its description.
