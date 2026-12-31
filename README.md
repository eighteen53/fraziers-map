# Frazier’s Store Locator

Paste the following into a Squarespace Code Block in HTML mode (not Display Source):

```html
<div id="fraziers-map"></div>
<script defer src="https://cdn.jsdelivr.net/gh/eighteen53/fraziers-map@18fe7f4777dd6103cf905d36e7f013c3afbbc3a6/locator.js"></script>
```

Store data is maintained in the [website feed Google Sheet](https://docs.google.com/spreadsheets/d/1nagPIXkunX8NKpeQ9qVBJ0cHJ3ukcSiRaCN2plVPmRE/edit). The sheet is read-only to public visitors; authorized editors can update rows. Keep only public store information in the feed. Coordinate pairs are latitude and longitude. If the feed is unavailable, the map uses its bundled snapshot. Use a new pinned commit URL for code changes, not for routine Sheet edits.

The map uses Leaflet 1.9.4 and OpenStreetMap tiles with attribution. Review tile-provider suitability for production traffic. Hall’s Corner is marked coming soon; confirm Madras ZIP and Senoia telephone before supplying or changing them.
