# Privacy Policy

**Lockscreen Feed**, Android app
Effective date: 23 December 2026

Lockscreen Feed draws tiles of information, such as prices, news or today's calendar events,
on your lock-screen wallpaper. This policy explains what data the app handles, where that
data goes, and how to delete it.

## Summary

- The developer does not collect, receive or store any of your data. The app has no
  developer servers, no analytics, no advertising and no account.
- To fill in AI tiles, the app sends the titles and prompts you wrote to the AI provider you
  choose, OpenAI or Google Gemini, using your own API key.
- Once you add an API key, the example tiles in a new install download public data from
  Open-Meteo, Frankfurter and NASA. Tiles you add from the tile library may also use
  Wikipedia. This shows those services your IP address.
- Calendar events are read only if you add a calendar tile and allow access. They are never
  sent to an AI provider or to the developer.
- Your API keys are stored encrypted on your device.

## Data the app handles

### Tiles sent to the AI provider

When AI tiles are updated, the app sends a request to the provider selected in Settings:
OpenAI (`api.openai.com`) or Google Gemini (`generativelanguage.googleapis.com`). The request
contains:

- the title and prompt of each AI tile being updated
- your phone's current date, time and time zone
- for tiles with a page link, including example and library tiles, the link and text from that page
- for tiles with *Remember between updates* on, the notes the AI wrote for that tile on its
  earlier updates, such as values it showed before

If you turn on web search for a tile, the provider may search the web to answer it. Don't put
anything in a tile's title or prompt that you don't want to send to the provider.

Updates run when you ask for one and, if *Update automatically* is on, in the background on
the schedule you set. You can turn automatic updates off in Settings. Without an API key,
the providers can't fill in any tile.

These requests go directly from your device to the provider, under your own API key. The
developer never sees them. The provider's handling of this data is covered by its own terms
and privacy policy:

- OpenAI: <https://openai.com/policies/privacy-policy>
- Google: <https://policies.google.com/privacy> and the Gemini API terms,
  <https://ai.google.dev/gemini-api/terms>

### Example and library tiles and their data sources

A new install starts with example tiles, and you can add more from the tile library. Some of
them already have a link, so the app downloads public data from these services without you
adding a link yourself:

- **Open-Meteo** (`api.open-meteo.com` and `air-quality-api.open-meteo.com`): weather, moon
  phase, sunrise and sunset, air quality and pollen. The app doesn't use your location. These
  tiles are set to London unless you pick another city in the tile library or change a tile's
  link, and Open-Meteo receives the coordinates of that place. Terms and privacy: <https://open-meteo.com/en/terms>
- **Frankfurter** (`api.frankfurter.dev`): exchange rates. Website: <https://frankfurter.dev/>
- **NASA** (`www.nasa.gov`): the Image of the Day feed. Privacy policy:
  <https://www.nasa.gov/privacy/>
- **Wikipedia** (`en.wikipedia.org`): events that happened on today's date. Privacy policy:
  <https://foundation.wikimedia.org/wiki/Policy:Privacy_policy>

The air quality, sunrise and sunset, and Wikipedia tiles are not in a new install. The app
contacts Wikipedia and the air quality service only if you add those tiles. Looking through
the tile library downloads nothing from any of these services.

Updates download nothing from these services until you add an API key. After that, the app
downloads from them on each update. It also does so if you tap Check on one of these tiles'
links, with or without a key. As with any page you link, each service sees your IP address and
the technical details described below.

To stop these downloads, delete the tiles or change their links. Turning off
*Update automatically* stops the background ones.

### Web pages you link

If you give a tile a page link, the app downloads that page directly from its website, when you
tap Check and on each update. Like any visit, this shows the website your IP address. The
request also includes a general browser description, which is the same for every user and
doesn't identify your phone. The app sends no cookies or login.

### Calendar events (optional)

If you add a calendar tile and allow calendar access, the app reads today's events from the
calendars on your phone and shows their titles and start times on the wallpaper. The app only
reads your calendar; it never changes it. Events are not sent to an AI provider or to the
developer.

Anyone who can see your lock screen can read what is on the wallpaper, including event
titles. The most recent events shown are saved on your device and may be part of your Android
backup, as described below. You can withdraw access at any time in Android's app settings.

### Background photo (optional)

If you choose a background photo, the app keeps its own resized copy in its private storage.
The app can't see any other photos. The photo is not sent to an AI provider or to the developer.

### API keys

Your API keys are stored in Android's EncryptedSharedPreferences, protected by a key in the
Android Keystore. They are excluded from Android backups and device transfers. Each key is sent
only to the provider it belongs to.

### App data on your device

Your layout, tile titles and prompts, settings, background photo, the text last shown in
each tile and the AI's notes for tiles that remember between updates are stored in the app's
private storage. If Android backup is on for your device, this data, including the calendar events last shown, may be included in your Google account
backup or copied when you move to a new phone. API keys are never included.

## Permissions

- **Internet and network state:** to contact the AI provider, the data sources of example and
  library tiles and pages you link, and to follow the *Wi-Fi only* setting.
- **Set wallpaper:** to update your lock screen.
- **Calendar (read only):** asked for only when you use a calendar tile.

## What the app does not do

- It does not sell your data. Your prompts go only to the AI provider you choose. Data sources
  and linked websites see only the download requests described above.
- It does not use analytics, crash reporting or advertising SDKs.
- It does not request location, contacts, camera, microphone or storage permissions.

## Security

API keys and AI requests are sent only over HTTPS.

## Keeping and deleting your data

- Deleting a tile removes its title and prompt from the app. Its last text and notes are
  cleared at the next update.
- A tile's notes are deleted when you tap *Clear* under them, turn off *Remember between
  updates* or change what the tile asks for.
- Removing the background photo deletes the app's copy.
- Uninstalling the app, or clearing its storage in Android's settings, deletes everything it
  stored on your device. The current wallpaper stays until you change it.
- Android backups can be deleted in your Google account's backup settings.
- To remove data from OpenAI or Google, use the data controls of your account with them.

## Children

The app is not directed at children and is not meant for users under 18.

## Changes

If this policy changes, the updated version will be published at this address and the
effective date above will change.

## Contact

Questions about this policy: Milan Lazarević, <milan.lazarevic.dev@gmail.com>
