# Claude Prompt

Put photos of your two sketches in the `sketches` folder first. Then copy everything below the line into the Claude Code panel in VS Code and fill in every [bracket]. Type `@` to point Claude to a file.

---

I'm an interaction design student.
My hand-drawn sketches of an opening pase, homepage, and two detail pages are @sketches/[DatabaseScreen1], @sketches/[DatabaseScreen2], @sketches/[DatabaseScreen3], and @sketches/[DatabaseScreen4]. They're for a website that archives 41 observations of play at Northeastern University. Please replace @index.html with my website, built as a working web page, and keep all the code in that one file. Don't change anything in the data or photos folders.

**The Data**
All 41 entries the site must include are in @data/play-time-database.csv. Use only this data. Don't invent entries, fields, or details. Every entry must appear on the homepage. Show each entry's photo using the path in its photo column, for example photos/row-02.jpg. Row 26 also has a video in its video column, and row 17 has no photo.

**My Sketches: Homepage**
I organized the homepage primarily by [Time], with the location of the heartbeat representing the time of day. The left represents 12:00AM, the right end represents 11:59AM.

- Please include my definition: [Play at Northeastern is a voluntary, purposeful, and spontaneous exploration; it is a choice to participate in an activity often completed for the enjoyment it brings.]
- Colors: [ #00A651 = Curiosity, #FFF200 = Instant Gratification, #0000FF = Chance/Luck, #92278F = Collectables, #EE2A7B = Urgency, #E9783B = Challenge, #687E2F = Visibility, #C49A6C = Other]
- Typefaces: [Roboto]
- Size or position means: [heartbeat position closer to the left of the line = time closer to 12:00AM on the day, heartbeat position closer to the right of the line = time closer to 11:59PM on the day, heartbeat spikes with a big height = farther from Boston, heartbeat spikes with a low height = closer to Boston, number of spikes in a heartbeat = number of people involved in the entry]
- What you can tap/click: [Each heartbeat line opens to it's entry's detail page on datascreen3; tapping on the heartbeat on the datascreen3 opens to more details like on datascreen4; clicking the arrows on datascreen3 moves users to the next data entry at the closest time of day; back buttons allow users to move back to their last page]

**My Sketches: Detail page**
When someone clicks an entry, show an initial detail page with: [name, date, time of day, number of people, location relative to Boston, feeling, pull]. 
Include a way back to the homepage.

When the entry is clicked on again, show an even more in-depth and clear page like on DatabaseScreen4 with: [name, date, time of day, place, description, the Insight quote, feeling, pull, and key tool]. Include a way back to the previous detail page of DatabaseScreen3.


**Design**
Don't design it for me.
Match the layout of my sketches as closely as you can.
Default colors to black, white, and gray unless I indicate otherwise.
Make it mobile friendly: the layout should work on a phone screen, with text readable without zooming and tap targets big enough for a finger.
Don't add hover effects or tooltips. Everything should work by tapping or clicking, and nothing should be hidden behind a hover.
Follow usability and accessibility best practices.
If something in my sketches is unclear, tell me what you assumed instead of guessing silently.

The only page you can adjust for me is DatabaseScreen2. Right now the location of the heartbeat varies on each line, some being more to the right, some being more to the left. However, I want them in chronological order. So the leftmost heartbeat starts on the top, and the rightmost heartbeat is on the very bottom. Additionally, I want the "pull" color to be shown on the homepage heartbeat too. E.g. the pull color on DatabaseScreen 3 is the #E9783B orange.

Lastly for clarification, DatabaseScreen1 is the opening page. This opening page is supposed to be an animated heartbeat monitor, that then shrinks/transitions seamlessly into the database of 41 heartbeats
