This channel basically has all the features a typical user would need- so the idea is all an end user (e.g you, the reader) need to do is modify the feed url to populate the channel. 

The Channel supports 3 types of content:

1. Normal Short form videos

2. Series content

3. Audio-only content (Music, podcasts)

The Channel can support all these at once, or you can choose to forgo some types of content. It is all dependent on what content you want on your channel!

So for example, if you only want to show videos, remove the node called "Music" from the JSON feed and you will not see any musical titles in the channel.

Simiilarly, if you only want to show series, you can remove "Movies" and "Music". Feel free to mix and match as much as you like.

This brings us to the first part of using this channel:

### Part one: Customising the feed

You can find the feeds in [this](https://github.com/Keepingshtum/CP2/tree/master/feeds) section. There's two, feed, and feed_recco. As the name might suggest, there's one for using a recommender system (not implemented in the channel, but can be used to actually fetch recommendations if needed)

Observe the fields carefully- 


~~~ 
"movies": [
    {
      "id": "00004",
      
      "title": "Arduino Tutorial",
      
      "releaseDate": "2015-06-11",
      
      "shortDescription": "Curious about how to solder a connection on an Arduino board? Look no further!",
      
      "thumbnail": "https://fremicro029.xirvik.com/downloads/Thumbnails/ArduTech.png",
      
      "genres": [
      
        "technology"
        
      ],
      
      "tags": [
      
        "tech"
        
      ],
      
      "content": {
      
        "dateAdded": "2015-06-11T14:14:54.431Z",
        
        "captions": [],
        
        "videos": [
        
          {
          
            "url": "https://fremicro029.xirvik.com/downloads/Roku%20videos/Tech/Tech.mp4",
            
            "quality": "UHD",
            
            "videoType": "MP4"
            
          }
          
        ],
        
        "duration": 38
      }
    },
~~~
This is how a typical entry will look. You will need to modify all these fields to replace the stock footage with your own content.
This applies to all video form fields. Note that while you can put anything in the "tags" field, the genre needs to be one of the fields in the genres section [here](https://developer.roku.com/en-ot/docs/specs/direct-publisher-feed-specs/json-dp-spec.md#genres)

The quality can be SD/HD/UHD.
videoTypes can be found [here](https://developer.roku.com/en-ot/docs/specs/direct-publisher-feed-specs/json-dp-spec.md#video) (see the videotype section of the table)

Series fields start off with a series title, then a list of episodes subdivided into seasons. The format remains the same for individual videos, however.

For the sake of parsing music/audio only items conveniently, audio item URLs are also listed under the "videos" content field in the feed. No need to worry- as long as you're inputting these under the "Music" heading, the channel will know what to do with the MP3!

You need to replace all the links with your own, replace the titles and the relevant fields, then host your feed.json on a webserver somewhere.

(To do: Address replacing feed link in config)

**Important note**: This implementation has been done using a simple seedbox with basic authentication. You'll need to enter these details in the authentication fields (To do: address this in config)

If you're using a non authenticated web server e.g something like a website server which serves MP4 files without authentication, you're fine. 

If you're using a CDN which has a separate Auth key, there's a bit of code-tweaking to be done. (To do: address this in config)


### Part two: Configuring Channel Logos and theming 
Head over to the [images](https://github.com/Keepingshtum/CP2/tree/master/images) folder.

Here, you will find a full set of images that you will need to replace (named *exactly* the same, mind) to replace your logos in the channel.

There's three sets of images:

icon(side and focus)- these will be seen from the Roku home screen.

splash(hd and fhd)- for the splash screen, i.e the screen the users will see on channel entry

logo- this is for the channel overhang, which will always be displayed on the left hand corner of the channel.

(optional) bar.9.png- a 9-patch image to configure the colour of the progress bars. This can be left as-is, if you prefer.

One last thing: Head over to the [manifest](https://github.com/Keepingshtum/CP2/blob/master/manifest) file and change the title to your channel name.

(Quick note: on updating your channel, you'll have to increment your build versions to comply with Roku certification here)

And you're done! Having replaced all these files and updating your feed, re-zip your files and sideload onto the Roku and voila- you have your own custom roku channel!

### Features that can be customised currently

The channel content and descriptions ([how?](https://github.com/Keepingshtum/CP2/wiki/Using-this-repository---Customising-this-channel/#part-one-customising-the-feed))

The channel icons/ overhang ([how?](https://github.com/Keepingshtum/CP2/wiki/Using-this-repository---Customising-this-channel/#part-two-configuring-channel-logos-and-theming))

The endcard UI ([how?](https://github.com/Keepingshtum/CP2/wiki/Customising-endcards))

The layout of some elements on the details screen. ([how?](https://github.com/Keepingshtum/CP2/wiki/Customising-the-Details-View-Elements))

The layout of some overhang elements. ([how?](https://github.com/Keepingshtum/CP2/wiki/Customising-the-overhang))


### Additional Customisation that needs a bit of tinkering with code

**One can disable autoloading to provide support on legacy Roku devices**.

Do this by commenting out the code as mentioned in DetailsView.brs - you need to disable preloading as soon as details view is called. 

Then you need to remap calling videoview.brs on pressing "Play" or "Continue Watching".