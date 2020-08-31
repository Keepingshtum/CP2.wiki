List features that ran into blockers here, and solutions already tried to prevent time wastage

### 1. Progress bar: Proper Customisation

Why this hasn't happened yet:

The progress bar by default is inbuilt into the MediaPlayer.brs node. What this means is, at best, one can disable it by scaling it down to 0,0 (inefficient use of resources.) Even after scaling down, one still needs to manually draw a progress bar, i.e constantly rescale a rectangle over every second. This, again, is not a great implementation, not to mention, has to account for 3 different screen resolutions. There is the added risk of not being supported on further Roku OS versions as the SDK updates, as compared to SGDEX which has guaranteed long term support.

Approaches I have tried:

- Scaling the progress bar

- Tweaking the Trickplaybar fields (current approach, using a 9 patch png file)

- Manually walking through the debugger to select fields to try and change the trick-play bar attributes (very risky, as noted by a Roku Dev forums member)

Additional things to keep in mind when implementing:

Roku Certification specifies that some sort of trick-play feedback must be provided to the user on fast-forward or rewind; what this means is the progress bar should update accordingly on fast forward, not stay frozen and update at resuming playback. If not, AT LEAST there needs to be a BIF Trick play animation (ala Youtube Scrubbing)

### 2. Subtitles and Trickplay BIF files support

Why this hasn't happened yet:

I actually got pretty far with this, as I made a sample .srt which was running fine on VLC. Appending it to the feed works as well, and the Subtitles indeed show up as an option in the context menu. The content handler, therefore, should be parsing it just fine. It's just that when one tries to switch to the new subtitle file, no text shows up and the video player defaults to the default audio. I didn't have time to investigate further, but I'm quite stumped on what could be the hold-up. Similar story with Trickplay BIFS- they parse fine on the content handler, just need to add the right fields during Media node creation.

I have left the Subtitles handling code and .srt file in the feeds for further investigation.

### 3. Watchlist features

Why this didn't happen yet:
Spent a significant amount of time to only realise that it's better to use an external service for the watchlist. A quick rundown of why:
- You can track users cross-platform, not restricted to the Roku account
- You don't have to deal with running of the minuscule registry space
- Don't have to deal with memory errors in the registry.

Approaches I tried:

- RoRegistry approach (similar to how Bookmarks are implemented)

- Updating the feed in real-time on the watchlist (potentially dangerous/ not viable- since every user will need a separate feed maintained)

- Textfile approach- WriteAscii function doesn't seem to work and needs to write entire file again according to docs

Note: RoRegistry also seems to interfere with bookmarks (Video Bookmarks aren't saved to Registry properly sometimes) 

### 4. Video Previews on Thumbnail focus

Why this didn't happen yet:

I explored how to do this and did some preliminary work, but ended up focusing on other, more pressing aspects of the channel. I, however, talked to a Roku Dev about this, and here's the approach they suggested:

Possible Approach:

- Put a <Video> object behind your <Poster> (full screen or similar)

- Observe the rowItemFocused (if it’s a rowlist)

- When focus changed stop the video (if playing or buffering) then fetch the preview URL from the item

- Set the video object’s content to the said URL

- Set m.video.control to “play”

- If m.video.state will be playing (usually comes after the buffering state) change the opacity of the Poster to 0 and the video’s opacity to 1

- I’d do the opacity change with an animation where optional = true

Note from the Dev: lower-power Roku devices do not like a video node with any part of its frame offscreen. Our original implementation of this had letterboxed preview videos that would require us to shift the video player up to delete the top, black bar. That was a bust. Our video production folks had to recut all of the preview videos to put all of the black bits at the bottom of the video so we could pin the edges of the Video object to the edges of the screen.

Personal Note: It's doable, but it's a massive rework of how the existing CHannel works. This would call for a large section of the Gridview to be rewritten as one needs to implement the video preview logic (This means calling a mini Media view), creating the relevant events and listeners, and a bunch of other hidden tasks besides. Attempt with caution!

### 5. Unit testing

Why it wasn't done: Roku has come up with a static testing tool which evaluates your channel automatically- removing the need for a lot of tests. So, I prioritised time elsewhere instead of implementing in-house testing for now. For a larger channel, it might be worthwhile to have internal tests to understand what's going wrong a bit better.