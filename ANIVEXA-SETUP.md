# AniMolly + Anivexa API

AniMolly now has an optional Anivexa episode/provider layer.

## 1. Run Anivexa

Use the upstream Anivexa-API repository:

https://github.com/walterwhite-69/Anivexa-API

Run it with Node.js, then note its URL, for example:

`http://localhost:4000`

## 2. Point AniMolly at it

Open the browser console on AniMolly and run:

```js
localStorage.setItem('animolly-anivexa-api', 'http://localhost:4000');
location.reload();
```

For a deployed instance, replace the URL with your API URL.

To switch back to the default endpoint:

```js
localStorage.removeItem('animolly-anivexa-api');
location.reload();
```

## 3. What AniMolly now does

- Maps the selected anime to its AniList ID.
- Requests `/episodes/:anilistId` from Anivexa.
- Displays SUB and DUB episode lists grouped by episode number.
- Keeps provider information attached to each episode.
- Requests the selected episode's source through Anivexa.
- Uses hls.js for HLS playback where supported.
- Displays returned English subtitle links when supplied by the API.

The frontend is deliberately separated from the provider implementation so the provider layer can be updated without redesigning AniMolly.
