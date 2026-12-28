# Audity DJ for AudioMuse-AI

The talking DJ for the Audity music app, as a plugin for [AudioMuse-AI](https://github.com/NeptuneHub/AudioMuse-AI). The DJ talks from your own server, for Navidrome, Jellyfin or Plex, whichever AudioMuse-AI is connected to. Once the plugin is installed, Audity finds it on its own: the DJ shows on every device signed in to your music server, and it talks with the phone locked.

## Built-in or AI Hub

Theo, the DJ, has two brains to choose from, on the plugin's page. You can switch at any time.

| | **Built-in** | **AI Hub** (preview) |
|---|---|---|
| **Runs on** | your server, alone | your server, with a Mac or a PC with an NVIDIA card on your network |
| **What Theo says** | lines recorded ahead, about 256,700 of them | every line written on the spot, about your own listening |
| **What you can ask for** | a song, an artist, an album, a genre, a decade, a mood | the same, and very specific requests |
| **Downloads to your server** | about 5 GB, 7.3 GB on disk | about 0.9 GB, 1.9 GB on disk |
| **To set it up** | the four steps under [Install](#install) | the same steps, with [AI Hub](#ai-hub) as step 2 |

Each downloads only what it needs, so AI Hub works without Built-in's voice on your server. Not sure? Start with Built-in: it needs no other machine.

## What you need

- **[AudioMuse-AI](https://github.com/NeptuneHub/AudioMuse-AI) 3.7.0 or later**, running and connected to your Navidrome, Jellyfin or Plex. Its own README covers installing it, most often with Docker Compose.
- **AudioMuse-AI's port 8000 open on your home network**, as its compose file publishes it (`ports: - "8000:8000"` on the flask container), so your phone can reach it. Audity looks for it at your music server's address on that port. If it's on another machine or port, you type its address in Audity (below).
- **Audity on your iPhone or iPad (iOS 27 or later), signed in to the same music server** AudioMuse-AI is connected to. The DJ uses the account Audity already signs in with; there's nothing more to sign in to.
- **On the server:** for Built-in, about 7.3 GB of disk and up to 1.6 GB of memory once the voice is in (about 8.5 GB free while it first downloads); for AI Hub, about 1.9 GB of disk (3 GB free while it downloads) and little memory. Either way, the internet while it downloads (from github.com, pypi.org and download.pytorch.org).

## Install

1. **Add the plugin.** In AudioMuse-AI, open **Plugins → Repositories** and add:

   ```
   https://raw.githubusercontent.com/rexmoriarty/audity-dj-plugin/main/manifest.json
   ```

   Then under **Manage Plugins**, install **Audity DJ** and tap **Apply now (restart)**.
2. **Choose how Theo runs.** Open **Audity DJ** in AudioMuse-AI's menu. For Built-in, tap **Download Built-in**: it's about 7.3 GB on disk, once, and it goes on if you close the page. For AI Hub, pick it there and follow [its own steps](#ai-hub) instead. An admin of your music server can start Built-in's download from Audity too, under the DJ's switch.
3. **Let Audity find it.** In Audity, open **Settings → Radio & Autoplay**. The DJ's switch shows there by itself. The first time, Audity asks to find devices on your local network: allow it, or it can't reach your server at home.
4. **Play it.** In Audity, open **Stations** and play **DJ**.

The next part is only for AI Hub.

## AI Hub

AI Hub gives Theo a chat model of his own, on a machine on your network. A program called Audity Hub brings it, his voice and his hearing, and keeps them and itself up to date.

**1. Put Audity Hub on that machine.** It can be one of these:

- **A Mac with Apple silicon**, macOS 14 or later.
  1. Install [Ollama](https://ollama.com) and open it. In its settings, turn on **Expose Ollama to the network**, so your server can reach it.
  2. Open Terminal, paste this and press Return:

     ```
     curl -fsSL https://github.com/rexmoriarty/audity-dj-plugin/releases/download/hub-1.6.1/install.sh | bash
     ```

  It needs about 25 GB free the first time. Near the end, Theo says a line and the hub hears it back, so you know it works.
- **A Linux machine with an NVIDIA card** of about 12 GB, with Docker and the NVIDIA Container Toolkit. In a terminal, paste this:

  ```
  curl -fsSL https://github.com/rexmoriarty/audity-dj-plugin/releases/download/hub-1.6.1/audity-hub-1.6.1-docker.tar.gz | tar -xz && cd audity-hub && docker compose --profile chat up -d --build
  ```

  It brings an Ollama of its own. If the machine has one already, leave out `--profile chat` and put `AUDITY_HUB_OLLAMA=http://host.docker.internal:11434` in a `.env` file in that folder.

**2. Find it.** On the plugin's page in AudioMuse-AI, under **Theo's Brain**, pick **AI Hub**, type that machine's IP address and press **Find**. If AudioMuse-AI runs on the same machine, leave the address empty.

**3. Turn it on.** Press **Test and Turn On**. It checks that Theo writes, picks a song and talks from there, and only then turns AI Hub on. If something doesn't pass, it says what, and nothing changes. Once it's on, what Theo knows of the music (0.9 GB) downloads to your server by itself.

**Good to know**

- Theo's models are in that machine's memory only while someone has the DJ on: his chat model takes about 6 GB, and his voice and hearing about 6 GB more.
- If that machine is off, Theo says so in Audity. Built-in doesn't take over by itself; you can switch on the plugin's page, once its voice is downloaded.
- **Built-in's voice on your server isn't used** while AI Hub is on, and isn't held in memory. The plugin's page has **Remove It** beside it, for its room on the disk back.
- **Audity Hub updates itself** from version 1.6.0 on. When a newer one is out, the hub downloads it from this repository's releases, checks it, and tries it out beside the one that's running. It takes over while no one has the DJ on, and the hub is away for a moment as it does. If the new one doesn't start on that machine, the one before it goes on. The plugin's page says which one is running and how an update is going. A hub from before 1.6.0 needs its installer run once more. So does one in Docker when a new version needs other packages, and the page says when that is.
- **Theo stays up to date.** When there's a newer model or voice, the hub downloads it from this repository's releases, checks every file, and changes over while no one has the DJ on. The plugin's page shows how far along it is, and **Check for Updates** there looks right away. There's nothing to install again. It never touches your other models in Ollama, or Ollama's settings.
- **To turn updates off**, for the hub and Theo's models alike, install it with `AUDITY_HUB_UPDATES=off`.
- **Nothing found?** Check the address, that the machine is on and awake, and that its firewall lets your server reach ports 8000 (Audity Hub) and 11434 (Ollama).

## Updating and keeping it

New versions show under **Manage Plugins**, and updating keeps the downloaded voice. What each version changed is under **What's new** at the end of this page.

To keep the voice when AudioMuse-AI's container is re-created, keep its plugin folder on your disk. If your compose file doesn't already, add this under the flask container's `volumes:`:

```yaml
      - ./plugins:/app/plugin/installed
```

## If Audity doesn't find it

Audity says why on the DJ's pages, in Settings → Radio & Autoplay. By what it says:

- **"It needs AudioMuse-AI with its Audity DJ plugin on your server."** Nothing answered as the plugin. Check that it's installed and AudioMuse-AI restarted (step 1). If AudioMuse-AI isn't on your music server's machine, Audity finds it by itself where the plugin announces itself on your home network with Bonjour (since 1.12.0). That's heard only with AudioMuse-AI's container on your network: `network_mode: host` on the flask container, or a macvlan network. On Docker's usual network the announcement stays inside Docker, so there, or if it's not on port 8000, type its address under **Get the DJ → AudioMuse-AI Address**: its machine's IP address or name with the port, as `nas.local:8000`. It can be changed later under **Settings → Radio & Autoplay → AudioMuse-AI Address**, as after moving AudioMuse-AI to another machine.
- **"AudioMuse-AI didn't answer."** Check that it's running and that port 8000 is published (see What you need), then type its address as above.
- **You sign in to your music server with an https address** (as `https://music.example.com`): at home, Audity tries that name's home address on port 8000 where your network answers the name with one, and otherwise the https address itself, which needs the one proxy rule under Away from home. Or type AudioMuse-AI's home address, as above.
- **"AudioMuse-AI can't reach your Navidrome (or Jellyfin, or Plex) at the address it has saved."** In AudioMuse-AI's settings, give your music server's network address: its machine's IP address or name with the port, as `http://nas.local:4533`. Inside Docker, `localhost` is AudioMuse-AI's own container, not your server.
- **"Audity DJ on your server turned down your sign-in."** AudioMuse-AI is connected to another music server than the one Audity is signed in to. Connect it to the same one, in its settings.
- **"Audity isn't allowed on your local network."** Turn on Local Network for Audity in iPhone Settings → Apps → Audity.
- **"That isn't an address Audity can read."** Type its machine's IP address or name with the port, as `nas.local:8000` or `http://nas.local:8000`.
- **The voice didn't download.** The plugin's page in AudioMuse-AI says which step failed and, since 1.12.0, what the download said last. Most often the server couldn't reach github.com, pypi.org or download.pytorch.org; tap **Try Again** once it can. The steps are written to `download.log` in the plugin's files folder, inside AudioMuse-AI's container.

## What it does

The plugin is what runs inside AudioMuse-AI: the app's sign-in, what the DJ remembers in AudioMuse-AI's database, AudioMuse-AI's analysis and searches, and this page. The DJ itself, its voice, its hearing of what you say, the request reader and the artists' facts, is Audity's DJ engine: a program of its own that the plugin downloads, starts and talks to on your server only (since 1.9.0).

- **Says the DJ's lines from Theo's bank:** about 256,700 sentences made ahead with Qwen3-TTS (Apache-2.0), each a clip, so most lines are ready at once. Only what the bank can't have, the names of songs, artists and albums most of all, is said on your server's processor by [Pocket TTS](https://github.com/kyutai-labs/pocket-tts) (Kyutai; code MIT, weights CC-BY-4.0), its weights trained further on Theo's voice and its decoder retrained on his sentences, in Theo's voice, in about a second. A line waits a few seconds at most for its names, then goes without them, so the DJ never waits.
- **Reads what you ask the DJ, on your server,** for the Audity builds that send it (since 1.8.0): your words against your own library (play something, starting with a song, no more or less of something, more like this, something different, your most played, new releases, deep cuts, throwbacks), with no language model on the server or the phone. A mood that names nothing ("something chill for a rainy night") also goes to AudioMuse-AI's own text search, where CLAP is on in its settings and your library has been analyzed with it. The next songs' names are said ahead, so the DJ's lines come back at once. Since 1.10.0, a request names what it names, whole (a song by its exact title, an album, an artist), says where it goes (now, after the song on, or into your queue), and is read for what it asks beside the names: what the music is for, your own listening, an artist's newest, first or best, the song on, a question about it, and names misheard. Since 1.11.0, a name misspelled or misheard is the one in your library it's closest to, an artist, an album, a song or a genre, with what's spelled right first; and since 1.10.1, a kind of music asked for in the plural is your genre of it. Since 1.15.0, an artist asked for alone ("Michael Jackson") plays only that artist, set after set, in Audity from build 35 on, while "and similar", "artists like Prince" or "Steely Dan radio" brings in others like them; and names written with symbols or numbers for letters (P!nk, Ke$ha, deadmau5), letters said one by one (INXS, U2, R.E.M.), letters like Ø, and a name a letter off from an ordinary word (The Weeknd) are found in your whole library, by rules, never a list of names. Since 1.18.0, what a request says its music is ("movie hits from the 80s") is found from your own library's tags, not a list of words; "something I like", "something I haven't played" and "recently played" are read; and, in Audity from the build after 45, when you played it ("music I heard last October") and several things asked at once, each in its turn. Since 1.19.0, in Audity from build 46, what your tags say: a song's length ("songs under three minutes"), its tempo, who made it ("produced by Quincy Jones", "featuring Drake"), live, acoustic or remixed versions, your stars, an instrument your credits name, and soundtracks by what their albums say they're from ("movie soundtracks from the 80s"), or none of those ("keep it clean", "no live versions"); and things to do rather than to play: skip, go back, start over, pause, talk less or more, a favorite or not, stars, "don't play this again", or the DJ off. Since 1.23.0, which part of an artist's career you ask for ("their early stuff", "late Steely Dan"), by the years of their own albums in your library; what the music's for however it's said ("songs for when it's raining", "music for working out", "something to fall asleep to"), which plays by how it should feel without CLAP too; and "this whole album". Since 1.24.0, a song asked for the end of the set ("end with Blue in Green", "save Save the Last Dance for Me for last"), long requests of many parts read part by part, and songs named a small word off or with their words swapped ("blue is green").
- **Thinks where you choose (Theo's Brain):** Built-in, on this server alone, or AI Hub, with a chat model made for this DJ alone. That model is asked two short things: what to play, from what the plugin finds in your music for your words, and what to say, from a few short notes. Every name and number Theo says must come from your music or your own words, or the line is written again. The plugin's page has **Try Theo**, which asks him as your app would, shows what it would play and plays his line, and **Theo's Last Lines**, with what each one answered.
- **Hears what you say to the DJ, on your server** (since 1.14.0, for Audity from build 28 on): Audity sends what its mic heard to your server, where [Whisper](https://github.com/openai/whisper) (OpenAI, MIT; its small English model, run by faster-whisper on CTranslate2) hears it, with your most played artists' names, so a request is heard the same from every iPhone, iPad and Mac, and your library's names as you say them. It takes one to three seconds on a processor. Where Whisper isn't in yet, Audity hears on the device as before.
- **Theo** was designed from a written description, so his isn't a real person's voice. His bank, and on an AI hub his own voice trained from it, are the DJ's only voice.
- **Remembers what the DJ said and played** for each account, so the DJ on one device knows what another played this week.
- **Works with your server's internet down,** once it's installed: the voice, the names, what you say and ask, the artists' facts and what it remembers are all on your server. Only installing, downloading the voice and updating need the internet.
- **Keeps the last 150 lines it made**, so a line said before comes back at once.
- **Finds songs that sound alike** from AudioMuse-AI's analysis, in the library of the server the app signed in to.

## What it takes

- **Disk:** with AI Hub alone, about 1.9 GB, the fact sheet. With Built-in, about 7.3 GB once the voice is downloaded, Theo's bank 3.7 GB of it, the fact sheet about 1.9 GB, its Python packages about 1.1 GB and Whisper about 0.5 GB.
- **Memory:** with Built-in, about 1.6 GB, Whisper up to 0.8 GB of it. Once they're downloaded, the voice and Whisper stay loaded, so the DJ is ready the moment you start it.
- **Processor:** 1 thread while it speaks, and half its threads, 4 at most, while it hears what you say. A line of the bank's sentences alone is ready at once; one with a name in about a second on a desktop processor.

## Sign-in and privacy

- **Audity signs in with the account it already uses** on your music server, and the plugin checks it with that server. For Plex, the account's name comes from plex.tv the first time a device signs in, and is kept on your server (by a hash of the sign-in, never the sign-in itself), so later sign-ins are checked by your Plex server alone, the internet up or not. A check is remembered for 10 minutes.
- **Only AudioMuse-AI admins** can use the plugin's page: downloading or removing the voice, trying a line, and seeing which accounts use the DJ.
- **Kept on your server only:**
  - in AudioMuse-AI's database: each account's DJ's last 30 lines, and the songs it played in the last 3 days;
  - also there, since 1.9.0 and only for Audity builds that send them: every song the DJ played each account, when, on which device and whether it was skipped, and each set's idea, kept for good;
  - also there, since 1.31.0 and only for Audity builds that send them: every song each account played, from Audity's own play history, with when, on which device, whether it was skipped and whether you or the DJ chose it, kept for good, for AI Hub's history;
  - also there, since 1.8.4 and only for Audity builds that send them: the bank sentences each account has heard, and when, up to 200,000 an account;
  - in the plugin's folder: the last 150 lines, as sound;
  - also there, since 1.39.0, for AI Hub: what each account has told Theo it loves, never wants to hear or wants less of (listed on the plugin's page, each with a button to undo it), which stories it's been told, and Theo's last 3,000 lines to it, for him to look back on when you ask what he told you; since 1.39.1 also the day (like Christmas) Theo last wished it well on, and its phone's region, for which days are kept there;
- **Looked up on your server:** your library's artists, and when their albums came out, in the artists' facts, the MusicBrainz recording IDs your songs' tags carry (whether a song is a cover or from a soundtrack), and each song's pace, key, energy and moods in AudioMuse-AI's own analysis of your music.
- **What you say to the DJ** (since 1.14.0) comes from Audity to your server only, and is heard there. The sound isn't kept, and the log notes only how long it was and how long it took to hear.
- **With AI Hub on** (since 1.27.0, only once an admin saves it): what you ask, what the plugin finds in your music for it, what's on, and a few notes on what you've been playing go to Theo's model at the address saved on the plugin's page, and Theo's lines to Audity Hub's. Since 1.29.0, with Audity Hub 1.2.0, what you say to the DJ (the recording, and the artists' names it may say) goes to Audity Hub's Whisper too, to be heard there instead of on this server. Pick machines on your own network to keep it all at home. With Built-in, nothing goes to either.
- **With AI Hub on**, the plugin looks at this repository's `theo.json` for newer releases of Theo's models (since 1.36.0): at most once an hour while the DJ's in use, and when you press **Check for Updates**. Nothing of yours is sent with it.
- **Nothing is sent anywhere else.** The DJ engine comes down when the plugin first starts (about 414 KB, checked against its SHA-256). With AI Hub, the artists' facts come down as an admin turns it on, and nothing else. The voice's download, for Built-in, comes only when an admin starts it: PyTorch for processors, Pocket TTS, Whisper's runtime and the Python packages they need, all at fixed versions, and the bank, the artists' facts and Whisper from this repository's releases (Hugging Face only if GitHub can't be reached), each file checked against its SHA-256.

## Settings

Set in the flask container's environment, if ever needed:

- `AUDITY_DJ_THREADS`: how many processor threads the voice uses (Pocket TTS's own 1 by default, the quicker).
- `AUDITY_DJ_NAME_WAIT`: how many seconds a line waits for its names before it goes without them (12).
- `AUDITY_DJ_BONJOUR`: `off` keeps the plugin from announcing itself on your network (on). Since 1.12.0.
- `AUDITY_DJ_BONJOUR_PORT`: the port it announces, where AudioMuse-AI's isn't 8000 (8000).

## Away from home

Away from home, Audity looks for the plugin at the HTTPS address you reach your music server at (Audity's newer builds). To have the DJ there, add one rule to the reverse proxy in front of your music server: send the path `/plugins/audity_dj/app/` to AudioMuse-AI's port 8000, with the path kept as it is. Send only that path, not the rest of AudioMuse-AI. Every request on it is checked against the music server's own sign-in.

```nginx
location /plugins/audity_dj/app/ { proxy_pass http://audiomuse:8000; }
```

```
handle /plugins/audity_dj/app/* { reverse_proxy audiomuse:8000 }
```

The first is nginx and the second is Caddy, with `audiomuse` standing for AudioMuse-AI's address on your server. In Nginx Proxy Manager, add it under **Custom Locations** on your music server's proxy host.

## Where the downloads come from

**No Hugging Face account is needed.** The files come from this repository's own releases: [audity-dj-engine-1.43.0](https://github.com/rexmoriarty/audity-dj-plugin/releases/tag/audity-dj-engine-1.43.0), the DJ itself; [pocket-tts-1](https://github.com/rexmoriarty/audity-dj-plugin/releases/tag/pocket-tts-1), [Pocket TTS](https://github.com/kyutai-labs/pocket-tts)'s English tokenizer by [Kyutai](https://kyutai.org), unchanged, under [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/); [bank-theo-v4](https://github.com/rexmoriarty/audity-dj-plugin/releases/tag/bank-theo-v4), Theo's bank, in two parts, with the voice for names: Pocket TTS's English weights trained further on Theo's voice, and its decoder retrained on his sentences, under [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/); and [artist-facts-8](https://github.com/rexmoriarty/audity-dj-plugin/releases/tag/artist-facts-8), the fact sheet, made from [MusicBrainz](https://musicbrainz.org)'s data under [CC0](https://musicbrainz.org/doc/About/Data_License), with pages on songs, albums and artists shortened and lightly reworded from [Wikipedia](https://en.wikipedia.org)'s articles under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/); and [whisper-small-en-1](https://github.com/rexmoriarty/audity-dj-plugin/releases/tag/whisper-small-en-1), [Whisper](https://github.com/openai/whisper) small.en by OpenAI, converted for CTranslate2 in 8 bits, under the MIT License.

## What's new

**Updating from 1.46.1:** press **Download the Update** on the plugin's page once (**Update the Voice**, with Built-in): it brings the new music encyclopedia, 0.85 GB to download and 1.9 GB on the server's disk. The one before is removed once it's in, and Theo goes on with it till then. The plugin fetches its new engine (429 KB) by itself, and Theo's new model (5.8 GB) reaches AI Hub's machine by itself while no DJ is on. With AI Hub, what Theo tells is right much more often, he can go further into a story or find another one, songs are found though their tags are untidy, and one song asked for after another comes straight after it. On AI Hub's machine there's nothing to do; a Mac shows the hub as "Audity Hub" in its Login Items, instead of "python", if you run [Audity Hub 1.6.1](https://github.com/rexmoriarty/audity-dj-plugin/releases/tag/hub-1.6.1)'s installer again.

**Updating from 1.46.0:** nothing to press. The plugin fetches its new engine (414 KB) by itself. With AI Hub, Theo can no longer be left without a word for the rest of a sitting: the DJ used to hang up on Ollama to stop a sentence that broke one of his rules, and now and then Ollama passed his model nothing more after that. The DJ now lets it finish. Built-in is as it was.

**Updating from 1.45.0:** nothing to press. The plugin fetches its new engine (414 KB) by itself, and with AI Hub Theo's new model (5.8 GB) reaches its machine by itself while no DJ is on. Asked for a story, Theo tells it as his notes have it far more often and says so when he has none, he repeats himself much less over an evening, and a song's own story is no longer told as another artist's song of the same name. Built-in is as it was.

**Updating from 1.44.0:** the plugin fetches its new engine (414 KB) by itself. If you use AI Hub, run Audity Hub's installer on its machine one last time (the plugin's page has **Show Me How**): from [Audity Hub 1.6.0](https://github.com/rexmoriarty/audity-dj-plugin/releases/tag/hub-1.6.0) on, it updates itself. Built-in is as it was.

**Updating from 1.43.0:** nothing to press. The plugin fetches its new engine (414 KB) by itself. If you use AI Hub, Built-in's voice isn't held in your server's memory any more, and you can take it off the disk with **Remove It** on the plugin's page (about 5 GB).

**Updating from 1.41.1:** press **Update the Voice** on the plugin's page once: it brings Theo's bank at a third of the size (3.5 GB to download; it needs about 6 GB free while it's under way, and gives about 9 GB back once the old one is removed). Theo keeps talking from the bank he has until then. The plugin fetches its new engine (412 KB) by itself. With AI Hub, Theo's new model reaches its machine by itself while the DJ is off: he keeps it quick unless he has a story worth the time, remembers what he's told you, and tells you again when you ask ("what did you just say?", "what did you tell me about Queen?"). If AI Hub is on a Mac, run [Audity Hub's installer](https://github.com/rexmoriarty/audity-dj-plugin/releases/tag/hub-1.5.1) there once more: it puts right requests by voice that got no answer. From an earlier version, this one update covers them all.

**Updating from 1.41.0:** press **Update the Voice** on the plugin's page once: it brings the music encyclopedia with its artists' names put right (602 MB to download, 1.6 GB on the server's disk; the one before is removed once it's in). The plugin fetches its new engine (403 KB) by itself, and nothing changes on AI Hub's machine. With AI Hub, Theo now has what's written of Tchaikovsky, The Jackson 5, T.I., Nelly and hundreds of others he couldn't find by the names most people's music has them under. From an earlier version, this one update covers 1.41.0's too.

**Updating from 1.40.0:** press **Update the Voice** on the plugin's page once: it brings the new music encyclopedia (600 MB to download, 1.6 GB on the server's disk; the one before is removed once it's in). The plugin fetches its new engine (401 KB) by itself, and Theo's new model reaches AI Hub's machine by itself while the DJ is off. With AI Hub, ask Theo about any song, album or artist: he has a page on 83,797 songs now, and he's friendlier company.

**Updating from 1.39.1:** press **Update the Voice** on the plugin's page once: it brings the new fact sheet (376 MB to download, 1.3 GB on the server's disk; the one before is removed once it's in). The plugin fetches its new engine (379 KB) by itself, and nothing changes on AI Hub's machine. With AI Hub, ask Theo what a song is about or why it was written: he has it for 5,369 songs, checked against their articles, and says so where he doesn't know. He answers sooner, too.

**Updating from 1.39.0:** press **Update the Voice** on the plugin's page once: it brings the corrected fact sheet (377 MB to download, 1.3 GB on the server's disk; the one before is removed once it's in). The plugin fetches its new engine (370 KB) by itself, and with [Audity Hub 1.5.0](https://github.com/rexmoriarty/audity-dj-plugin/releases/tag/hub-1.5.0) Theo's new model (5.8 GB) comes to AI Hub's machine by itself while no DJ is on. With AI Hub, Theo follows you when you change the order in the same breath, says only what he knows of how a song sounds, wishes you a merry Christmas (once, and on other such days too), and has every story of his checked again, with the loose ones told anew or left out; a bonus song on a reissue is no longer said to be from the old album or its year.

**Updating from 1.38.0:** press **Update the Voice** on the plugin's page once: it brings the new fact sheet (377 MB to download, 1.3 GB on the server's disk). The plugin fetches its new engine by itself, and with [Audity Hub 1.5.0](https://github.com/rexmoriarty/audity-dj-plugin/releases/tag/hub-1.5.0) Theo's new model (5.8 GB) comes to AI Hub's machine by itself while no DJ is on. With AI Hub, Theo answers from the fact sheet, has true stories to tell, goes back to what you asked for earlier, and keeps what you never want to hear.

**Updating from 1.37.2:** nothing to download by hand, and nothing to do on AI Hub's machine: the plugin fetches its new engine (339 KB) by itself, and with [Audity Hub 1.5.0](https://github.com/rexmoriarty/audity-dj-plugin/releases/tag/hub-1.5.0) Theo's new model (5.8 GB) comes to it by itself, or as you press **Check for Updates** on the plugin's page, and takes over while no DJ is on. Until then the one you have goes on. With AI Hub, Theo is told how a song sounds by AudioMuse-AI's own analysis rather than guessing, carries on with an artist who's already on, and tells you by name what isn't in your music. You can ask for "Queen and others like them", "ABBA if I have any, otherwise Queen", or a few songs off one album. With Built-in, nothing changes.

**Updating from 1.37.1:** nothing to download by hand, and nothing to do on AI Hub's machine: the plugin fetches its new engine (336 KB) by itself. With AI Hub, orchestral music starts with an orchestra, not a piano on its own, and Theo only names instruments he knows are in the music. A song you left paused isn't talked about as if you were listening to it. He can also answer about your queue once your Audity app sends it, which it doesn't yet. With Built-in, nothing changes.

**Updating from 1.37.0:** nothing to download by hand, and nothing to do on AI Hub's machine: the plugin fetches its new engine (333 KB) by itself. With AI Hub, Theo says hello as himself now and then, or with a kind word for your day, the first time he's on in a day. A set is no longer called all one kind of music because its first song is, and he opens a set with something to say, not only the decade it's from. With Built-in, nothing changes.

**Updating from 1.36.0:** the plugin fetches its new engine (about 330 KB) by itself. If you use AI Hub with [Audity Hub 1.5.0](https://github.com/rexmoriarty/audity-dj-plugin/releases/tag/hub-1.5.0), there's nothing to do on its machine: Theo's new model (5.8 GB) comes to it by itself, or as you press **Check for Updates** on the plugin's page, and takes over while no DJ is on. Until then the one you have goes on. His lines are longer and warmer, and he can be asked for far more: music by your listening, several things at once, and questions about your listening and your music. What he can't do from there, he says. With Built-in, nothing changes.

**Updating from 1.35.1:** the plugin fetches its new engine (about 310 KB) by itself. Its page is new, and sets up either Built-in or AI Hub a step at a time. If you use AI Hub, install [Audity Hub 1.5.0](https://github.com/rexmoriarty/audity-dj-plugin/releases/tag/hub-1.5.0) over the one on its machine once, before or after this plugin (**Show Me How** on the page has the command). From then on Theo's model and voice update by themselves, or when you press **Check for Updates** on the page. Until then everything goes on as it was. A song Theo names is always the one that plays, who it's by is always said, and he no longer gives another song as the reason for the one you asked for.

**Updating from 1.35.0:** nothing to download by hand, and nothing to do on AI Hub's machine: the plugin fetches its new engine (306 KB) by itself. A song, an album or an artist you ask to hear plays right away, however you put it, and the first request after an update or a restart is quicker. With AI Hub, an artist you ask for mostly starts with a song of theirs you play, and Theo says you've had a lot of someone on only when they're among your most played artists this month.

**Updating from 1.34.1:** if you use AI Hub, update [Audity Hub to 1.4.0](https://github.com/rexmoriarty/audity-dj-plugin/releases/tag/hub-1.4.0) on its machine first, then this plugin: Theo now has a chat model of his own, which Audity Hub 1.4.0 brings, and AI Hub uses no other. If the plugin goes first, AI Hub has no model to ask until the hub is updated. Then open the plugin's page and press **Test**. With Built-in there's nothing to do. The plugin fetches its new engine (304 KB) by itself.

**Updating from 1.34.0:** nothing to download by hand: the plugin fetches its new engine (282 KB) by itself. With AI Hub, Theo brings on the song, album or artist you ask for, always by name, with what he makes of it and one true thing about it, and what he says of your listening is checked against your plays first.

**Updating from 1.33.2:** nothing to download by hand: the plugin fetches its new engine (277 KB) by itself. "80s pop" is pop and not pop rock or pop rap, an album is found by its first words, and a song asked for by title and artist with no "by" ("Photograph Def Leppard") is theirs. With AI Hub, each play of yours is counted once, so what Theo says of your listening is true, and he pauses where he should, ends on what you asked for and repeats himself less.

**Updating from 1.33.1:** nothing to download by hand: the plugin fetches its new engine by itself. With AI Hub, what you ask for next is a new request: "80s pop" after an artist you'd asked for is eighties pop by anyone. "Just the rock ones" or "make it sadder" still changes what's on.

**Updating from 1.33.0:** nothing to download by hand: the plugin fetches its new engine (266 KB) by itself. With AI Hub, Theo's first try at a line is the one you hear, with more life in it and fewer facts read out, and a request whose line speaks of the song that was on is answered quicker.

**Updating from 1.32.4:** nothing to download by hand: the plugin fetches its new engine (262 KB) by itself. With AI Hub, Theo talks like a host who knows you, doesn't repeat himself, and only speaks of what's really playing. Ask for a song by a line you half remember, for one sad song next, or change part of what's on ("make it sadder") and keep the rest.

**Updating from 1.32.3:** nothing to download by hand: the plugin fetches its new engine (258 KB) by itself. With AI Hub, Theo knows how long it's been since he was last on with you, doesn't tell you what day it is for no reason, and what he says of your listening is checked against your plays; you can ask for a song without its exact name ("the king's song from Hamilton"), and a song you add for next is said to be coming. Built-in plays an album you ask for whole.

**Updating from 1.32.2:** nothing to download by hand: the plugin fetches its new engine (245 KB) by itself. A song you ask for by its title and artist is found when the title was heard wrong ("So Easy by Dua Lipa" is her "Go Easy"), and with AI Hub an album plays whole or some of it, as you ask, and Theo no longer tells you which button you pressed.

**Updating from 1.32.1:** nothing to download by hand: the plugin fetches its new engine (242 KB) by itself. With AI Hub, Theo says every line in his lively voice, takes you from one song to the next and ends on the song and who it's by, and says no more of your listening than he's told.

**Updating from 1.32.0:** nothing to download by hand: the plugin fetches its new engine (240 KB) by itself. With AI Hub, Theo brings each song in as it sounds, by AudioMuse-AI's own analysis of it: lively for something upbeat, low and unhurried for something slow or sad, calm in between. On an Audity Hub older than 1.3.0 every line had been said in his calm mood. He says a line a sentence at a time, which has more life in it, and his lines are no longer turned away for a title's own words, such as "How Will I Know" or an album called "The Collection".

**Updating from 1.31.0:** nothing to download by hand: the plugin fetches its new engine (236 KB) by itself. With AI Hub, a chat model that thinks before it writes, such as Qwen, has Theo talking again: on 1.31.0 its thinking could use up all the room for his line, so nothing was said. With Ollama, the DJ's requests ask it not to think, and Open WebUI or anything else asking the same model keeps its own setting; a model another app has loaded already is used as it is. The DJ's mic stops as soon as what you've said sounds finished, which 1.31.0 meant to do and didn't. The plugin's page says where each line's time went on your hub: loading the model, reading, writing.

**Updating from 1.30.0:** nothing to download by hand: the plugin fetches its new engine by itself. With AI Hub, a song you ask for plays where Built-in would play it, and Theo's line says what really happens; every line he says is the model's own (one it writes against his rules twice isn't said, and the plugin's page says why); he's told what you and the DJ played lately, and picks how to say each line from his voice's moods. To have the hub load Theo's voice and Whisper only while a DJ session is on, and hear you before voicing a line, update [Audity Hub](https://github.com/rexmoriarty/audity-dj-plugin/releases/tag/hub-1.3.0) to 1.3.0 by running its installer again.

**Updating from 1.29.0:** nothing to download by hand: the plugin fetches its new engine (225 KB) by itself. With AI Hub, your hub now holds its model for exactly as long as a DJ session is on: turning the DJ on loads it, turning it off frees the hub's memory at once, and opening Audity no longer loads it. A phone that goes away with the DJ on (its battery dies, it leaves the Wi-Fi) ends its session about 2 minutes after it last checked in. The plugin's page shows how long your hub took to load the model.

**Updating from 1.28.0:** nothing to download by hand: the plugin fetches its new engine (222 KB) by itself. With AI Hub, your hub now keeps its model loaded for 30 minutes after the DJ last used it instead of for good, so its memory is freed when no one's listening. Theo's lines are passed on as they're said, for Audity builds that play them that way, and a line the app is waiting on goes before one made ahead. To have what you say heard on the hub's GPU, update [Audity Hub](https://github.com/rexmoriarty/audity-dj-plugin/releases/tag/hub-1.2.0) to 1.2.0 by running its installer again.

**Updating from 1.27.1:** nothing to download by hand: the plugin fetches its new engine (219 KB) by itself. With AI Hub, your hub now keeps its model loaded and loads it as the app opens, so a session's first line no longer waits for it. Theo's lines between songs say why a song is coming and one true thing about the artist.

**Updating from 1.27.0:** nothing to download by hand: the plugin fetches its new engine (215 KB) by itself. If you use AI Hub, open the plugin's page: the Model list now shows every model your hub has, so check it's the one you want (a 35B-A3B is several times quicker than a dense 31B), then **Test** and **Save**. Theo now names a classical work the way you'd say it, so his lines on the hub are written once and come sooner.

**Updating from 1.26.0:** nothing to download by hand: the plugin fetches its new engine (213 KB) by itself, and Theo stays Built-in, as he was. To try AI Hub (preview), install [Audity Hub](https://github.com/rexmoriarty/audity-dj-plugin/releases/tag/hub-1.1.0) beside a chat model on a Mac with Apple silicon or a PC with an NVIDIA card, then on the plugin's page, under **Theo's Brain**, choose **AI Hub**, type the hub's address and press **Find**, pick a model, then **Test** (it also tests what the model knows), **Save**, and **Try a Request**.

**Updating from 1.25.0:** tap **Update the Voice** on the plugin's page or in Audity once (about 791 MB, and about 1.6 GB of free disk). It brings 10,151 new lines in Theo's voice that say what a set is and how it sounds in one sentence ("Here's some rock you haven't heard yet.", "Some of your favorite jazz, coming up."), across six kinds of set and 499 genres, and livelier takes of a few dozen hellos. The rest of the bank stays as it is and isn't downloaded again, and the DJ engine stays the same.

**Updating from 1.24.0:** tap **Update the Voice** on the plugin's page or in Audity once (about 438 MB, and about 1 GB of free disk). It brings the voice that says names trained further on the names it said unlike Theo's own voice, about 1,000 of the 2,300 most played artists' names it was tested on, each found by listening, none listed by hand: Juice WRLD is said as a word, not spelled out, and names in capitals like MGMT are still said as their letters. It copies Theo from a 4.6-second take of his. The rest of the bank stays as it is and isn't downloaded again, and the DJ engine stays the same.

**Updating from 1.23.0:** nothing to download by hand: the plugin fetches its new engine (166 KB) by itself. A song asked for the end of the set plays there, the DJ's music first ("play some Miles Davis and end with Blue in Green", "save Save the Last Dance for Me for last", "Cornfield Chase to end"), and the answer says "Ending with Blue in Green."; Audity build 48 plays it there, earlier builds after the first part, as before. Long requests of many parts are read part by part, finally, lastly and "close it out with" among them, parts counted off, "their later stuff", "no Al Green" and "but not Dreams", a band by its leader, and "something from Thriller" as the album. A song named a small word off, with its words swapped or a joining word left out, is found ("blue is green", "blue green": Blue in Green), and "similar" or "-ish" asks for others like them too. A title holding a word that splits requests stays whole ("end with At Last", "then Then Came You"). And Theo seldom calls the songs coming "a set".

**Updating from 1.22.0:** nothing to download by hand: the plugin fetches its new engine (161 KB) by itself. Which part of an artist's career you ask for is read: "their early stuff", "early Radiohead", "late Steely Dan" or "Taylor Swift's newer songs" plays the years of their first or last albums in your library, not any of theirs (said of the artist playing, "older" and "newer" are still before or after the song on). What the music's for is read however it's said ("songs for when it's raining", "music for working out", "something to fall asleep to"), as how it should feel, so it plays by that where CLAP isn't on too. "Play this whole album" plays the album of the song on. And Theo tells a song's days far more often than anything else on their day, in answers and set lines alike: its album came out this day years ago ("Here's Badfinger… Baby Blue. Fifty-five years old today.") or this week, and its artist's birthday, or born or formed on this day. Once told, a day is far less likely again that day, so it isn't said every time the song plays. That a song is your most played by its artist is said after its name, by her, him or them ("It's your top song by her."). And what Theo says of a song you ask for comes after its name, in words that point back to it ("Here's Fleetwood Mac… Dreams. That makes three plays of this one this week."), not before it as "this one" or "this next one".

**Updating from 1.21.0:** tap **Update the Voice** on the plugin's page or in Audity once (about 439 MB, and about 1 GB of free disk). It brings a decoder retrained for the voice that says names, so the names in Theo's lines keep the crisp top end of the sentences around them instead of sounding muffled next to them. The rest of the bank stays as it is and isn't downloaded again, and the DJ engine stays the same.

**Updating from 1.20.0:** nothing to download by hand: the plugin fetches its new engine (154 KB) by itself. A score whose tag doesn't say what it's from is said as a soundtrack, a film score only where its tag says film or movie; and, with Audity's next build, music asked for as a journey ("start with disco, move on to funk, and finish with some rock") plays each part in its turn.

**Updating from 1.19.0:** tap **Update the Voice** on the plugin's page or in Audity once (about 397 MB, and about 1 GB of free disk). It brings only what's new in Theo's bank: 2,720 more of his sentences, livelier hellos and openings, and a voice for names trained on Theo's own, so the names in his lines sound more like him and more of them are said right. The rest of the bank stays as it is and isn't downloaded again. The plugin fetches its new engine (153 KB) by itself.

**Updating from 1.18.0:** nothing to download by hand: the plugin fetches its new engine (153 KB) by itself. In Audity from build 46, you can ask by what your tags say (a length, a tempo, who made it, live or remixed versions, your stars, an instrument your credits name, soundtracks by what they're from) or leave those out, and tell the DJ what to do: skip, go back, start over, pause, talk less or more, add to your favorites, rate, "don't play this again", or turn it off. "Rumours and Aja" plays both, "Steely Dan, but not Aja" leaves the album out, "nothing before 1975" plays from 1975 on, and "my top songs this year" plays what you played this year. An artist you asked for is named once while the DJ stays with them. Earlier builds don't understand these requests.

**Updating from 1.17.2 or 1.17.1:** nothing to download by hand: the plugin fetches its new engine (143 KB) by itself, and the engine makes the bank's index of sentences once more (about 80 MB, a few seconds), removing the one it had. Theo varies more: an answer to a request starts with a yes and hands the music over naming the artist you asked for, a set's songs are handed over in many more ways, a month, count or place he's told you today is much less likely again, and the switch button's line says what it switches to and why. Requests read more, from "movie hits from the 80s" to "something I like" and "some recently played". With Audity from the build after 45, you can ask for what you played then ("music I heard last October") or for several things at once, and answers now and then say something true of the song from your history. Earlier builds work as before.

**Updating from 1.17.0:** nothing to download by hand: the plugin fetches its new engine (126 KB) by itself. When you ask for an artist, a genre or a mood, Theo no longer opens with *Sure, here it is.*, which is said of one song.

**Updating from 1.16.0:** nothing to download by hand: the plugin fetches its new engine (126 KB) by itself, and the engine reads the bank's sentences once into an index beside it (about 82 MB, a few seconds). Theo's lines are then chosen here on your server rather than on your phone, for Audity from the build after 40: the app no longer downloads the bank's sentences, so the DJ starts sooner and takes far less of the phone's memory, and what Theo has said is kept here for all your devices. Earlier builds work as before. If you haven't yet, tap **Update the Voice** for 1.16.0's bank.

**Updating from 1.15.0:** tap **Update the Voice** on the plugin's page once (about 8.3 GB, in five parts). It brings Theo's new bank, about 244,000 sentences instead of about 10,600, so the DJ has a line of its own for far more moments: every genre and era, a genre from an era, going from one to the next and coming back to one, and more about the artists. It needs about 10.4 GB free while it updates; each part is opened as it arrives, and the bank before keeps talking until the new one is all in, then it's removed. About 10.9 GB on disk in all after. The DJ engine updates itself (69 KB) and keeps a bank this size on disk, so it takes no more memory. Whisper, the artists' facts and everything the DJ remembers stay as they are.

**Updating from 1.14.0:** 1.15.0 needs nothing downloaded again but the DJ itself, a 65 KB update the plugin downloads on its own when it starts. An artist asked for alone plays only that artist in Audity from build 35 on (earlier builds, about half theirs as before), and names written with symbols, spelled out letter by letter or a letter off from an ordinary word are found as they're said. The voice, the bank, the artists' facts, Whisper and everything the DJ remembers stay as they are.

**Updating from 1.13.0:** tap **Update the Voice** on the plugin's page once (about 315 MB). It brings Whisper, OpenAI's speech recognition, with its small English model and the packages that run it, so what you say to the DJ in Audity is heard on your server, the same from every device, and your library's names as you say them; the DJ engine updates itself (65 KB). It takes about 0.5 GB more on disk and 0.8 GB more memory, and a request one to three seconds to hear. Audity uses it from build 28 on; earlier builds, and any before Whisper is in, hear on the device as before. The voice, the bank, the artists' facts and everything the DJ remembers stay as they are.

**Updating from 1.12.0:** tap **Update the Voice** on the plugin's page once (230 MB). It brings new artist facts for the DJ to tell: who's in a band whose lineup never changed, the city an artist comes from, the label an album came out on, and whether a song is a cover, with the year its original came out, or from a soundtrack. The old facts are removed once the new ones are in, and the DJ engine updates itself (63 KB). The voice, the bank and everything the DJ remembers stay as they are. Audity's DJ starts telling these with its next bank of lines.

**Updating from 1.11.0:** 1.12.0 needs nothing downloaded again. Where AudioMuse-AI isn't on your music server's machine, Audity finds it by itself on your home network, with nothing typed: the plugin announces itself with Bonjour, which is heard with AudioMuse-AI's container on your network (`network_mode: host`, or a macvlan network); on Docker's usual network, type its address in Audity as before. When the voice's download fails, the plugin's page shows what the download said last. Once the voice is in, the page says where the DJ is in Audity: open Stations and play DJ.

**Updating from 1.10.0:** 1.11.0 needs nothing downloaded again but the DJ itself, a 62 KB update the plugin downloads on its own when it starts. The voice, the bank, the artists' facts and everything the DJ remembers stay as they are. A name asked for misspelled or misheard is the one in your library it's closest to: an artist, an album, a song or a genre a letter or two off, or one that sounds the same ("fleetwod mac", "boss scaggs", "classic rokc"); what's spelled right still comes first. And a kind of music asked for in the plural is your genre of it: "musicals", "soundtracks", "show tunes" (from 1.10.1, which comes with it).

**Updating from 1.9.0:** 1.10.0 needs nothing downloaded again but the DJ itself, a 57 KB update the plugin downloads on its own when it starts. The voice, the bank, the artists' facts and everything the DJ remembers stay as they are. What you ask the DJ is understood, not only matched: a song by its exact title, an album or an artist, as you'd say it; "add this to the queue" and "play this next", with the song on playing on, and the DJ says when it plays; a change of vibe from the next song; songs for a rainy day, something you haven't heard in a while, an artist's newest album, more like the song on or the rest of its album, and who's singing. Audity's newer builds use it; older ones read requests as they did.

**Updating from 1.8.7:** 1.9.0 needs nothing downloaded again but the DJ itself, a 45 KB program the plugin downloads on its own the first time it starts. The voice, the bank, the artists' facts and everything the DJ remembers stay as they are. Everything works with your server's internet down, once installed: a Plex sign-in no longer asks plex.tv each time, once a device has signed in while the internet was up. It's also ready for the DJ to remember for good: your server can keep every song the DJ plays for you, on any device, and whether you skipped it, and every set it played, so Audity can rest songs by time and say when it last played you one; and Audity can ask how long each line lasts, so the DJ finishes talking before the singing starts. Nothing changes in what you hear until Audity's next update uses them.

**Updating from 1.8.6:** 1.8.7 needs nothing downloaded again. Years you ask for are the years that are read: "80s not 90s", "No, 80s" and "give me some 80s music" ask for the eighties, also where a song, album or artist in your library is called something like Give Me Some. Such a name still plays when you ask for it by name.

**Updating from 1.8.5:** 1.8.6 needs nothing downloaded again. On a first install, the DJ talks as soon as Theo's bank is in, while the artists' facts are still coming down, and stopping the download there keeps the bank. Audity can also see when an update is ready, for the same one **Update the Voice**.

**Updating from 1.8.4:** tap **Update the Voice** on the plugin's page once (173 MB). It brings the artists' facts, which the DJ will use in its lines about the music: who's a person or a band, when they were born or formed, where they're from, and their albums in order. The bank you have stays, and nothing is said differently yet: the lines that use the facts come with the next bank.

**Updating from 1.8.3:** 1.8.4 needs nothing downloaded again. It reads what you ask the DJ far more ways: decades and years as they're said or written, genres however they're spelled, names, and Audity's own suggestions.

**Updating from 1.8.2:** 1.8.3 needs nothing downloaded again. When AudioMuse-AI can't reach your music server at the address it has saved, as after moving the server to another machine, Audity says so, with the one step to fix it: update that address in AudioMuse-AI's settings.

**Updating from 1.8.1:** 1.8.2 needs nothing downloaded again: Theo's bank is the plugin's only voice now, and its page shows only the bank.

**Updating from 1.4 to 1.8.0:** 1.8.1 brings Theo's bank made again with his voice trained once more, so his moods come through more. Tap **Update the Voice** on the plugin's page once (0.33 GB). Only the bank comes down, the bank before keeps talking until it's in, and it's then removed.

**Updating from 1.3 or earlier:** 1.4.0 brings Theo's bank. Tap **Download the Voice** on the plugin's page once more. The earlier voices, NeuTTS Air and Ming, are removed once the bank is in, freeing their space (3.4 GB and 4.5 GB).

## License

The plugin's code, in this repository's `audity_dj-*.zip` from 1.9.0 on, is under the GNU Affero General Public License v3.0 (`LICENSE`), as AudioMuse-AI is. Audity's DJ engine, which the plugin downloads from this repository's releases and runs as a program of its own, isn't part of it: it's Audity's, under its own terms (`LICENSE.txt` in its release), and it credits Pocket TTS, Qwen3-TTS, MusicBrainz, Wikipedia and Whisper with the packages that run it in its `NOTICE.txt`.
