# Music Playlists v2 for Just Natsuki

A fan-made custom music playlist submod for [Just Natsuki](https://github.com/Just-Natsuki-Team/NatsukiModDev), built in Ren'Py 6.99 because someone (me) knew there had to be a better way than stitching a dozen songs together like some horrible human centipede made out of mp3s. I mean, I'd have settled for that if I could keep the music notifications working right. (Speaking of, I did eventually fix those too. [That's a different submod.](https://github.com/Zhaumbie/Fix-Special-Characters-for-Just-Natsuki))

<p align="center">
  <img src="media/JN-Music-Playlists-v2.png"  alt="Header image of Natsuki wearing Satchely's Winter Outfit, smiling at the camera with her Ren'Py For Dummies book in her hands" width="100%">
</p>

> [!WARNING]
> **This is an unofficial fan-made submod for Just Natsuki. It is not affiliated with the Just Natsuki team.**  
> The developers are **not responsible for troubleshooting this submod** or problems caused by installing it.  
>
> > Before installing, **please back up your persistent data:** [How to back up your JN persistent file](https://github.com/Just-Natsuki-Team/NatsukiModDev/wiki/04:-FAQ#can-i-back-up-my-save-data--how-do-i-find-my-persistent)

*Seriously please for the love of god it takes like zero effort, just back up your persistent file (it is a really good habit)*

---

## What is this?

**Music Playlists** adds playlist support to the custom music system. Instead of listening to Natsuki pick one loose custom track at a time and loop it for fifteen minutes, you can now give Natsuki a folder full of songs and she'll just play them! *Wild!* She can even shuffle them now. Apparently a lot of folks wanted that, but nobody ever told me. This is what happens when you don't tell me things, it takes me seven months to get around to an update.

To be fair, this is a pretty big update.

## Features

**Music Playlists** includes:
- **NEW!** playlist order (default), alphabetical order, shuffle mode, and full gremlin mode
- **NEW!** no more need to specify track lengths in `playlist.txt`
- **NEW!** forget the `playlist.txt` altogether (if you don't care about playback order)
- your usual support for `.mp3`, `.ogg`, and `.wav`
- simple, "set and forget" folder-based playlist management
- a custom playlist icon/graphic to make playlists subtly stand out in the music picker
- simply leave 'playlist mode' by opening the music menu and choosing literally anything except "Nevermind."
- macOS-friendly path handling through JN's existing custom music system (I can hear all four of you rejoicing)
- and an...

### Included demo playlist (!)

As a template, this release includes a `custom music` playlist containing:

- **9 copyright-free songs** hand-picked for a whole bevy of Natsuki vibes
- **playlist.txt** file that does double-duty as a complete tutorial on making your own playlists
- **track-licensing.txt** that I spent *hours* on to demonstrate that "copyright-free" claim

The included tracks are ready to use as a working example playlist. Since **JN's code ignores folders in the "custom_music" folder**, this means tracks you place into playlist folders are separate from the tracks that show up in the music picker. (If you want Natsuki to randomly pick one sometime, just keep a copy of that song in "custom_music".) You can use them as-is, swap 'em out, rename the playlist, or build your own playlist once you know what you're doing and you're ready to rev up your own Natsuki Radio. Huh. Maybe _that's_ what I should've called this submod...

## Frequently Asked Questions

### How do I tell Natsuki which playback mode to use?
She'll ask! When you choose a playlist, Natsuki now asks how you'd like her to play the songs.

### Will Natsuki still change songs on me?

Yeah I thought of that. This submod blocks JN's automatic random music changes, but only while a playlist is active (and Natsuki will tell you this upfront). Outside of playlist mode, the player's normal _Just Natsuki_ music settings are respected. This was a lot of work to make happen and I'll accept gluttonous accolades anytime, day or night.

### Didn't I need a playlist.txt file before? Do I still need one?

**Nope!** Not if you're a shuffle maniac.

Now, if you care about the order she plays them in, **then yes. Good news though:** that file's way simpler. Now all you need to do is pile filenames into a .txt and you're done. The included `tutorial.txt` makes it clear how easy this is. By default she'll play all the songs in your folders in alphabetical order. Supply her with a very simple `playlist.txt` file, and you can specify:

- playlist order of songs
- display names of songs (optional)
- which songs to skip (spoiler alert: by leaving them out of `playlist.txt`)

Why do any of that with a text file? Because Ren'PY 6.99 is *dumber than a sack of wet hammers*, that's why

### What's "Full Gremlin Mode"?

:)

___

## Installation

1. Back up your persistent file.
2. Download the latest release.
3. Copy everything inside the release's `game` folder into your Just Natsuki `game` folder.
4. Copy everything inside the release's `custom_music` folder into, you guessed it, your Just Natsuki `custom_music` folder.
5. Launch "Just Natsuki" and give her a little compliment. Girl deserves it.
6. Ask Natsuki to change the music.
7. Pick the playlist entry from the music menu.
8. Enjoy the sweet tunes.
9. Now read "playlist.txt" and go forth. I am a river to my people.

___

## Uninstallation

1. Close Just Natsuki.
2. Delete music_playlists_v2.rpy from your Just Natsuki `game` folder.
3. Optional: delete the playlist folders under the `custom_music` folder.
4. That's it.
---

## Bug reports

If you run into a bug, ~get the Raid can~ please log an issue saying as much of this as possible:

- what happened
- what you were doing right before it happened
- whether you were playing a playlist, loose custom track, built-in track, default music, or no music
- the contents of your `playlist.txt`
- the traceback, if the game threw one
- your operating system
- what other submods you have installed

Basically, as always, bring receipts.

---

## Credits

- Team Salvato for Doki Doki Literature Club
- The Just Natsuki Team for their work on Just Natsuki
- Toffeez_x, who designed the sick submod header I base all mine off of because theirs looked just that good
- The musicians and sources credited in `custom_music/track-licenses.txt`, you folks are the best
- Special thanks to my beta testers: Wowm & Zombie_B
