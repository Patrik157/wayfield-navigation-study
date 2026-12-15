# Wayfield

How much of a route do you remember once the directions disappear?

Wayfield is a browser-based HCI study of navigation and spatial memory in a small 3D town. It compares four ways of giving directions. The study measures how quickly people reach a destination, whether they can find their way back, and how accurately they remember where they went.

**[Open Wayfield](https://patrik157.github.io/wayfield-navigation-study/)** · English and Croatian · 20–25 minutes

## Taking part

Open Wayfield on a computer, choose a language, and select **Continue as guest**. After a short practice, you’ll complete eight routes. You’ll use each interface twice, once on a simple street layout and once on a more complex one. The order varies across participants.

| Interface | What you see on the way out |
| --- | --- |
| Minimap | A bird’s-eye view of the town showing your position, heading, and destination |
| Floating waypoint | A marker pointing toward the destination, even when buildings block the view |
| Navigation trail | A line on the ground following the shortest walkable route |
| Directional arrows | A cue for the next turn |

Move with **WASD**, look around with the **mouse**, and press **Esc** to pause. If the researcher has assigned a controller, the study will show the corresponding controls.

Guest sessions record your first name and surname alongside your responses and movement data. After the final questionnaire, keep the page open until you see confirmation that your responses were sent.

## Exploring the results

Sign in as a researcher and open **Analytics**. To compare how well people found their way back, select **Return** and leave all four interfaces selected. By default, the return and memory scores exclude trials where the participant ran out of time on the way out.

![Wayfield Analytics showing arrival times by interface and a movement heatmap](docs/analytics.png)

*The screenshot uses 24 simulated sessions. The values are for demonstration only.*

The heatmap shows the total time people spent in each 2 × 2 m cell. Use the dropdown above the map to explore one street layout at a time. Switch to **Paths** to see individual walks.

In **Participants**, expand a session to inspect a walk or exclude selected sessions from the analysis. Excluding a session leaves its original record intact. The **Survey** tab compares confidence with return success and shows how often a participant’s favorite interface was also their fastest.

Download the filtered walks or the summary by interface as CSV. You can also save the map as an SVG or print the current view to PDF.

## How it runs

Wayfield uses React and TypeScript, with Three.js for rendering and Rapier for movement and collisions. GitHub Pages serves the app. Guest results go to Supabase. Sessions started with **Start local session** stay in the researcher’s browser.
