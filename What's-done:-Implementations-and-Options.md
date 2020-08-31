All of these features have been built using SG tinkering on top of Roku SGDEX. 

1. The Main Grid

This is the first thing users see after they enter the channel. Built with the Gridview template. You can find customisation options [here](https://github.com/Keepingshtum/CP2/wiki/Customising-your-Grid). By default, a Zoom row list is used, and The view order is Continue Watching, "For You", "Movies", "Series", "Music" and "Podcasts". Feel free to change the order and mix and match to suit your needs.

2. The Details Screen

This is the screen that shows up when you click on any title in the channel. Built on the DetailsView screen, you can customise the buttons/options to your liking, disable/enable preloading and customise the description. For full customisation details, [click here](https://github.com/Keepingshtum/CP2/wiki/Customising-the-Details-View-Elements)

3. The Video Screen

The main screen where most of your viewers will be spending most of their time. Built on top of the MediaView screen. The content selected plays here. On fast forward/rewind, the progress bar shows visual feedback. Unfortunately, there's no trickplay BIFs or subtitles support at the moment. [See here](https://github.com/Keepingshtum/CP2/wiki/What's-left-to-be-done#2-subtitles-and-trickplay-bif-files-support) for an explanation.

4. Endcard Screen

This will prompt users to continue watching the next title in a playlist (if indeed the movie is in a playlist). It will play by default after 10 seconds of inactivity. If the user clicks around, the timer will stop and the user will have to manually select the title to move on. For full customisation details, check here. (ADD LINK)

5. Series Support

Basic Support for series content has been provided. Users can click into to a title to browse all episodes of all seasons. Bookmarking support is present to a limited extent (playing a series episode from the beginning causes errors sometimes, so disabled) but it's an option for those looking to index large series on their channels.

6. Bookmarking

All titles have bookmarking, i.e, the channel remembers what playback position a user clicks off on, on a title. Bookmarks are saved every 10 seconds of playback, (to account for crashes/power outages/etc.) as well as when a user pauses the playback, as well as when a user presses the back button to back out of a currently playing title.

7. Backend: Recommender Systems

While implementing the recommender system was beyond the scope of the project, I have implemented code which can query any backend via a request. Once a backend is plugged in, the channel will be able to display the recommendations under the "For you" Row list. I have included a dummy "For you" row to visualise how it might look.

8. Music Titles

Music is also supported on the channel. As with video lists, the next music track automatically starts playing the next one at the end of the track. No endcards for this type as obviously, people don't want to be asked to play the next track. Bookmarking is also disabled for this type of content.

9. Podcast titles

Similar to Music titles, this type is specifically catered to audiobooks/ podcasts. Unlike Music, Bookmarks and relevant support is included. Endcards are still disabled to ensure a seamless transition in case of audiobooks.

10.The Search View and More like this Support

Users can search for any title available in the channel, either by title or by tag. This view is also used for showing "More like this" titles for video titles, so users can quickly get new recommendations.

11. The Overhang

This is the "Navbar" present on all screens of the channel besides the video screen. Mostly cosmetic, there are options to show a clock, change the logo, etc. See here for full customisation options and how to (ADD LINKS)