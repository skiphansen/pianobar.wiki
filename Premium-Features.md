## "Station" Types

The Pandora Premium subscription adds the ability to search and play songs on-demand and to create playlists, as well as access to higher quality audio.

As a result in addition to Pandora stations and podcasts Premium subscribers have access to 
Playlists, Albums and Tracks.

| "Station" Type | Pandora<br>(free tier)  | Pandora Plus | Pandora Premium |
| - | :-: | :-: | :-: |
| Stations | Y | Y | Y |
| Podcasts | Y | Y | Y |
| Playlists | N | N | Y |
| Albums | N | N | Y |
| Tracks | N | N | Y |

## "Station" List

The "station" list may now contain 4 new "station" types.  

The third column before the title indicates what type the "station" is:

| "Station" type | |
| :-: | - |
|'A'| An Album Station. An ordered playlist with songs that were released on a particular album.|
|'C'| An podCast station. |
|'P'| Playlist Station. A list of one or more songs.|
|'T'| Track Station.  Just a single song.|

For example:
```
         0) q   60's Hippie Band Radio
         1)   P 60's Hippie Band Radio Thumbs Up
         2)   P Best Synthesizer Soundtracks for Films
         3)   T Big Train (From Memphis)
         4)   A Brent Lewis - Drumsex
         5) q   Brent Lewis Radio
         6) q   Brewer & Shipley Radio
         7)  Q  QuickMix
         8)   C The NPR Politics Podcast
[?] Select station:
```


## Filter command

By default Pianobar the select command will display all "station" types.
The filter command can be used to limit the list to a particular type.  

The default key binding for the filter command is 'f'.

A Premium subscriber will be offered these choices:

```
...{typed 'f'}...
        0) All
        1) Stations
        2) Podcasts
        3) Playlists
        4) Albums
        5) Tracks
[?] Select filter:
```

## Goto Command

While playing an album or playlist "station" you can skip to a specified song
by using the Goto command.

The default key binding for the Goto command is 'G'.

For example

```
...{typed 'f'}...
        0) All
        1) Stations
        2) Podcasts
        3) Playlists
        4) Albums
        5) Tracks
[?] Select filter: 3
         0)   P 60's Hippie Band Radio Thumbs Up
         1)   P 70s Funk Radio Thumbs Up
         2)   P Best Synthesizer Soundtracks for Films
         3)   P Crosby, Stills & Nash Radio Thumbs Up
         4)   P Crosby, Stills, Nash & Young Radio Thumbs Up
         5)   P Electronic
         6)   P Gary Moore Radio Thumbs Up
         7)   P John Fogerty Centerfield
         8)   P My Thumbs Up
         9)   P Oldies Party Radio Thumbs Up
        10)   P The Drop
        11)   P Top Dance Hits
        12)   P Your Blues Soundtrack
        13)   P Your Classic Rock Soundtrack
        14)   P Your Focus Soundtrack
        15)   P Your Party Soundtrack
        16)   P Your Rock & Roll Soundtrack
[?] Select playlist: 7
(i) Get tracks ... Ok.
|>  "The Old Man Down The Road" by "John Fogerty" on "Centerfield - 25th Anniversary"
(i) Get playback info ... Ok.
...{typed 'G'}...
        1) The Old Man Down The Road
        2) Big Train (From Memphis)
        3) I Saw It On T.V.
        4) Mr. Greed
        5) Searchlight
        6) Centerfield
        7) I Can't Help Myself
        8) Vanz Kant Danz
        9) My Toot Toot
        10) I Confess
[?] Select song: 8
|>  "Vanz Kant Danz" by "John Fogerty" on "Centerfield - 25th Anniversary"
(i) Get playback info ... Ok.
```
