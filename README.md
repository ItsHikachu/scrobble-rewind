# Scrobble Rewind

A swipeable year in review for Last.fm, covering the last 365 days: totals, a monthly listening receipt, top genres, songs, albums and artists, a top song journey, a time machine across earlier years, and a listening age.

It is a single static page (`index.html`). Everything runs in the browser.

## Use it

1. Turn on GitHub Pages for this repo: Settings, Pages, Source "Deploy from a branch", branch `main`, folder `/ (root)`.
2. Open the Pages link on your phone.
3. Enter your Last.fm username and an API key from <https://www.last.fm/api/account/create>.

The username and key are kept in that browser's local storage. The page calls the Last.fm API for plays and MusicBrainz for album release years. Results are cached for six hours; "Refresh data" on the last slide pulls again.

## How the numbers are made

- **Plays, rankings, months, streaks**: computed from every scrobble in the window (`user.getRecentTracks`).
- **Minutes**: an estimate. Track lengths come from Last.fm for the 100 most played songs; the rest use the average.
- **Genres**: community tags on the 30 most played artists, weighted by plays.
- **Listening age**: release years for the 75 most played albums come from MusicBrainz. The page finds the five-year span of release years with the most plays and assumes the listener was 16 to 21 when that music came out. Spotify's version also compares against listeners of the same age, which this page cannot do.
- **Sound status**: this page's own labels, based on how plays are spread across artists.
