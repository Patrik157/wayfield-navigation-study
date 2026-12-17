# Wayfield

How much of a route do you remember once the directions disappear?

Wayfield is a browser-based HCI study of navigation and spatial memory in a small 3D town. It compares four ways of giving directions. The study measures how quickly people reach a destination, whether they can find their way back, and how accurately they remember where they went.

**[Open Wayfield](https://patrik157.github.io/wayfield-navigation-study/)** · English and Croatian

## Taking part

Open Wayfield on a computer, choose a language, and select **Continue as guest**. You’ll practise walking, turning and placing a pin on a map. Then you’ll try each navigation tool for 30 seconds in a small practice town. A new destination appears each time you arrive. Pausing stops the countdown.

The four practice rounds take two minutes of active time in total. Their order is random. The study saves the order and the time allotted to each tool, but no practice paths or scores. The estimates below include practice.

| Study | Routes | Estimated time |
| --- | --- | --- |
| Standard (V2) | Eight routes, one per interface and street layout difficulty | 25–30 min |
| Extended (V3) | Two blocks of eight routes with different starting points and destinations | 40–50 min |

On each route, follow the assigned interface to the destination. Then walk back from memory and mark the destination on a map. In the extended study, you’ll also pick out objects you remember after each block. There’s time for a break between blocks.

| Interface | What you see on the way out |
| --- | --- |
| Minimap | A bird’s-eye view of the town showing your position, heading, and destination |
| Floating waypoint | A marker pointing toward the destination, even when buildings block the view |
| Navigation trail | A line on the ground following the shortest walkable route |
| Directional arrows | A cue for the next turn |

Move with **WASD**, look around with the **mouse**, and press **Esc** to pause. If the researcher has assigned a controller, the study will show the corresponding controls.

The last survey screen asks you to rank the four interfaces. Select your favorite first and your least favorite last. Select a card again to remove it, or use **Clear ranking** to start over. Check your order before choosing **Finish study**.

Guest sessions record your first name and surname alongside your responses and movement data. The extended study also records when an object is visible to the game camera. After the final questionnaire, keep the page open until you see confirmation that your responses were sent.

## Running a study

In **Configuration**, choose a protocol and the controls for new participants. Turn on **Pilot mode** for a rehearsal and turn it off before collecting the main sample. Pilot sessions have their own assignment sequence and results filter. Changing settings leaves registered sessions on their original protocol.

Each block covers all four interfaces on both simple and complex routes. Across eight consecutive assignments, every condition appears once in each position within a block. For the extended study, check the timing with a few pilot participants before scheduling sessions.

## Trying the experiment

Choose **Try a test run** on the welcome screen to walk through the full study without using a participant slot. The researcher can see your name and responses under **Simulations → Human tested**. Use **Continue as guest** when you are taking part in the actual study.

Researchers can open **Simulations** to test either protocol without changing the guest settings.

- **Watch live** shows one automated session in 3D at normal speed or up to 8×. Switch off automatic walking or random answers to handle that part yourself.
- **Instant batch** generates up to 1,000 sessions without opening the 3D view. Select a record to replay a walk or open **Simulation analytics** to inspect the group.

Simulations have their own storage, charts and CSV exports. They never enter the main or pilot results. The automated walker follows the route planner with some variation in speed, pauses and backtracking. Its answers are random. These runs are useful for testing the software and cannot establish how people navigate.

## Exploring the results

Sign in as a researcher and open **Analytics**. To compare how well people found their way back, select **Return** and leave all four interfaces selected. By default, the return and memory scores exclude trials where the participant ran out of time on the way out.

![Wayfield Analytics showing arrival times by interface and a movement heatmap](docs/analytics.png)

*The screenshot uses 24 simulated sessions. The values are for demonstration only.*

The heatmap shows the total time people spent in each 2 × 2 m cell. Use the dropdown above the map to explore one street layout at a time. Switch to **Paths** to see individual walks.

In **Participants**, expand a session to see the participant’s ranking and inspect a walk. Excluding a session leaves its original record intact. The **Survey** tab shows the number of votes for each place and the mean rank for each interface. It also compares confidence with return success and shows how often a participant’s favorite interface was their fastest. Earlier surveys without a full ranking still count toward favorite votes.

Open a recorded walk to play it back on the map. The blue dashed line shows the other direction. Select an event to jump to a wrong turn or to the moment a flag appeared.

**Study analysis** shows the results by trial, paired interface comparisons, and recording warnings. For V3, it also compares the two blocks and reports object recognition and false alarms. A visible object may still have gone unnoticed. The study does not track eye movements.

Download the filtered walks or the summary by interface as CSV. You can also save the map as an SVG or print the current view to PDF.

## How it runs

Wayfield uses React and TypeScript, with Three.js for rendering and Rapier for movement and collisions. GitHub Pages serves the app. Guest results go to Supabase. Sessions started with **Start local session** stay in the researcher’s browser.
