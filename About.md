Numu Tracker is meant to be a very focused app. It was created for one specific feature, and other features have formed out of it somewhat organically as I have used it. The first two core features are:

1. Provide notifications when new releases come out by a user's favorite artists.
2. Allow users to keep track of what they've listened to, like a to-do list.

Version 1.0 achieved both of these goals.

For future versions I'd like to add the following features.

### Discussion

I miss the types of discussions I would see around new music releases on WhatCD. I believe that was because the WhatCD community was full of music aficionados, and I hope that Numu Tracker attracts the same sort of community and that any discussion feature could be similarly fruitful. Discussions should be threaded.

Implementing this feature will require some work, since there will need to be a moderation system, and any front-end UI will have to require the user to create a unique username before posting comments.

### Apple Music Playback Integration (and Spotify?)

While I am happy with the fact that the app bounces you to Apple Music to listen to music, it would be much cooler if you could play music and add it to your library from inside the app. Apple Music's API supports these features.

This, too, is a big project, requiring the design and creation of playback interfaces and re-structuring some existing UI design. I haven't settled on what this would look like.

The app briefly supported Spotify links, but Spotify's search API took a dump on me at one point and I don't use Spotify so... whatever. But Spotify support should be added in at some point. This should be a feature request on APIv3 however.

### Recommendations

Since the system is collecting information about releases users have purposefully marked as listened to (since the process is totally manual) and artists they've followed, we should be able to find ways to use that information to create artist and release recommendations. Right now there isn't enough data to make this super useful, but I've played with a couple queries that show fruit.

### Additional User Statistics and Profiles

There should be automatically generated reports that show users what they've listened to overtime, as well as showing lists to users like "This is what you listened to from 2017" for formulating top lists and stuff like that. Could be cool if a user had their own profile page where they could highlight and comment on their favorite albums. We're getting into social network territory here, so maybe not this elaborate.