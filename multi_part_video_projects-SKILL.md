# Multi-Part Video Projects

## Lock the canon first

- Read the project canon files before you generate anything in a new message or a new chat. The canon is the user script and the story file, such as USER-SCRIPT.md and STORY.md in the project folder.

- Write the current canon in the project notes file with the hero, the opponent, the setting and the visual rules. List every superseded version beside it so no later round revives old characters or designs.

- Generate only from the current canon. Never reuse a clip, a character design or a prop from a superseded version.

- Reuse a superseded clip only when it shows no character and no version specific prop, such as a character free effects shot, and note the reuse in the ledger.

- Check the canon again when the user sends a new script or corrects a character. A new script replaces the old canon instead of adding to it.

## Build the parts without check-ins

- State the hard limits once at the start of the project. A message makes at most 6 clips of about 10 seconds, so each message adds about 1 minute, and the video tool tops out at 1280x720.

- Keep building the next part and joining it to the finished parts. Do not ask after each part whether to make the next one.

- Ask the user only when a decision is genuinely theirs, such as a new story direction, or when the user asked for a pause between parts.

- Keep a part ledger in the project notes file. Record each part with its clips, its duration, its status and the joined file name, and update it at the end of every round.

- When the user asks how long the video will take, answer from the part ledger. State how many parts and clips are done, how many remain, and the rate the finished parts took.

- Give a range, not a single number. Say what the range depends on, such as how many clips each message can make.

- Never give a new single point estimate after an earlier estimate was missed. Say the earlier estimate was wrong, state what is actually done, and give the remaining work in parts and clips.

- If the ledger gives no basis for a time, say so plainly. Report progress in completed parts and clips instead of a time.

- Resume from the ledger in a new message or a new chat. Never regenerate a finished part that already passed its checks, and never ask the user to repeat a decision the ledger already holds.

- When one clip fails or comes back wrong, redo or trim only that clip and record it in the ledger. Use the ai-video-master skill for clip prompts, consistency and frame checks.

## Check each clip before you join it

- Carry the canon character block word for word in every clip prompt, including effects shots, crowd shots and shots where the character is small or seen from behind.

- Use the full character block instead of a generic description such as a boy hero, since a generic description lets the model invent a different character.

- Check each clip at 3 seconds, 7 seconds and 9 seconds before you join it, and count hands and limbs in the final frame.

- When the user asks for a frame by frame check, check every second of every clip from 1 second to 9 seconds, check one frame on each side of every join, and check the final frame of the joined file.

- Record the frame by frame result in the part ledger with the number of frames checked and any clip you trimmed or redid.

- When a clip comes back with the wrong character, trim to the clean tail or redo only that clip, and record the cause in the ledger so the next prompt keeps the character block.

## Deliver a file that opens

- Check the joined file size and duration before you send it. Confirm the duration matches the parts in the ledger and check one frame on each side of every join.

- Treat 50 MB as a working ceiling for a file sent in chat. The 82 MB joined file did not open for the user and the 44 MB compressed copy did, so 50 MB is a working ceiling until a larger file is seen to open.

- When the joined file is over the ceiling, compress a phone friendly copy with ffmpeg and send that copy with the full version. Keep the full version on disk and name both sizes when you send them.

- Send the smaller copy when the user opens the video on a phone or over WhatsApp. The ice mage delivery used a 32 MB copy beside a 62 MB full version.

- If the user reports that a file will not open, compress it and send the smaller copy instead of sending the same file again.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- When the user wants the whole video in one message and the limits do not allow it, say the limit once, show the part plan and keep building instead of repeating the limit after every part.

- When a part is rejected, rebuild only that part from the current canon instead of restarting finished parts.
