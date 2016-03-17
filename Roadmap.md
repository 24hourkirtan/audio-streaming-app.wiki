## 0.8.x Alpha

Supports default streaming mode. 

The app will be able to play an Icecast (and probably also Shoutcast) audio stream which is a similar listener experience you might know from apps like TuneIn. If your streaming server offers more than one bandwidth like ours, the app will auto-select the most suitable stream quality according to the users available bandwidth, so that it's possible to also stream on mobile networks with 4G, 3G or even (a stable) Edge connection.

The app is very simple, there's no menu, only a play/pause button.

## 0.9.x Beta

Supports custom streaming mode.

The app will also allow listeners to stream their own selection of songs by browsing songs, albums or artists and either directly playing or adding them to a custom playlist. Listening to those tracks offline might be implemented in later versions.

* Off-canvas navigation as indicated in the [wireframes](https://github.com/24hourkirtan/audio-streaming-app/wiki/Wireframes), starting with Browse and Radio. The _Radio_ menu item links to the default streaming mode first implemented for the first alpha versions. The _Browse_ menu item links to a folder structure provided by the MP3 ID3 tag indexer and the underlying database based on our audio streaming APIs.
* The Browse screen can initially have the following top level categories: albums (events/locations), artists (kirtaniyas) and year. From there you can get to the second level which is either text or text/images based depending on how many levels there are in each respective category or sub-category.

The wireframes do not always have to be taken "literally". If there's an easier way of implementing the basic idea described here, you're welcome to keep it as simple as possible and leave more complex stuff for later beta or final versions.