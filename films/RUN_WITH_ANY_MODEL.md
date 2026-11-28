# Run any screenplay with any available video model

Choose the screenplay and the requested clip range. Use the screenplay as the fixed source and produce a separate prompt set for the selected model.

1. Read the complete selected screenplay and its batch instructions. Keep its scene IDs, dialogue, lyrics, speaker assignments, stage action, shot order and continuity.
2. Build one self-contained render prompt per source clip. Include its setting, visible action, cast, exact performed words or explicit NO VOCALS, camera, sound, selected references and ending state. Do not rely on chat history to fill missing context.
3. Translate only the prompt format and controls the selected model requires: duration, aspect ratio, image inputs, motion, audio, speech and continuity. Never rewrite the screenplay to fit a model.
4. If a model's duration limit conflicts with a source performance, split at a natural line or phrase boundary into consecutive output clips. Preserve all source words and actions; keep the original scene ID and add an output-part suffix.
5. Attach the actual selected original character and environment images when the model accepts image inputs. Use the prior approved ending frame for shot continuity when supported. A link or caption is not an image attachment.
6. Run the requested scope in source order and in its existing batch sizes. Do not restart numbering, skip an entry, add dialogue, invent a shot, or ask for a second go between clips in the requested scope.
7. Preserve accepted existing footage. A new-model run creates a new take; it never replaces the source or silently deletes an earlier take.
8. Return the model used, source IDs completed, actual output links/files, and the first unfinished source ID. Do not report a render unless the video was actually returned.

**Command:** `RUN [film name] [clip range or ALL] WITH [model]`

The command requests a model-specific render handoff and execution for that scope. If the current workspace has no connection to the selected video generator, produce the self-contained prompt packet and state that external rendering was not dispatched.