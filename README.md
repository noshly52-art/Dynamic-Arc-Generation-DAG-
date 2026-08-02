# Dynamic Arc Generation (DAG)

DAG is a script for Dungeon AI, based on SAE. It creates story arcs and automatically saves them to your Plot Essentials at a customizable interval.

It includes:
- A new turn check, so the cooldown only advances when you actually take a new turn, not on retries.
- The ability to regenerate arcs on an arc-generating turn through Retry.
- Manual arc generation.
- Two modes to generate short or long story arcs.
- A story card that lets you influence how the arc is generated.

## Installation

1. Create a new scenario or edit an existing one.
2. Go to Details, enable scripting, and click Edit Script.
3. Delete all content in the Library, Input, Context, and Output tabs.
4. Copy the content of each file here — DAG Library, DAG Input, DAG Context, DAG Output — into the corresponding tab in Dungeon AI.
5. Before closing the script editor, click the yellow Save button.
6. Click the play button next to it and take a turn. If no errors show up, the script is installed correctly.
7. If you get an error on your first turn, check each tab and make sure you copied the whole script and deleted everything that was there before. A missing `/` at the start, or a doubled `modifier(text)` at the end, will break the script. If you can't find the issue, clear everything and repeat steps 2-6.

## How to play

All instructions for using the script are in the story cards' notes.

## Script compatibility

The compatibility issues below might sound more disheartening than they actually are. Before creating the script, I did some research and didn't find a single script that uses Plot Essentials, so the odds of running into that conflict should be low — and even then, it's fixable. The prompt injection case is more common but has a fair chance of working fine. The Strip command conflict has a workaround, which is reasonable given DAG's long Interval Turns setting — it means other scripts using the same command will only occasionally misbehave, not constantly.

**1. Scripts that use prompt injection**
This one's tricky. If it's a simple prompt injection addition (which most scripts that use prompt injection do), it won't cause a script conflict — but the AI might get overloaded and ignore the instruction to start its output with "ARC:", which triggers a system message saying arc generation failed. If that message persists across retries, it's probably not going to resolve itself.

If it's a script that overwrites or edits prompt injection directly (I haven't seen one that does), DAG's own prompt will never get a chance to work.

**2. Scripts that use Plot Essentials as output**
The only real fix is to merge the two Plot Essentials builders. It's usually just editing and deleting a few lines, but it can get harder depending on how readable the other script's code is.

**3. Scripts that use a Strip command**
This includes Inner Self. There's a half fix: add Inner Self first, then DAG, so Dungeon AI runs Inner Self first and DAG after it. This causes DAG to overwrite Inner Self if they ever land on the same turn — which, given DAG's long interval, should be rare. This same ordering trick can work with other scripts too, but it'll interrupt whichever one runs a Strip command on that turn. I don't currently know of a way to fix this through a merge, though it might be possible.
