# Frazier’s Store Locator

Paste the following into a Squarespace Code Block in HTML mode (not Display Source):

```html
<div id="fraziers-map"></div>
<script defer src="https://cdn.jsdelivr.net/gh/eighteen53/fraziers-map@bdbe2c063cd25dad1a7fc3dc1b0cc1be4c577515/locator.js"></script>
```

Store data is maintained in the [website feed Google Sheet](https://docs.google.com/spreadsheets/d/1nagPIXkunX8NKpeQ9qVBJ0cHJ3ukcSiRaCN2plVPmRE/edit). The sheet is read-only to public visitors; authorized editors can update rows. Keep only public store information in the feed. Coordinate pairs are latitude and longitude. If the feed is unavailable, the map uses its bundled snapshot. Use a new pinned commit URL for code changes, not for routine Sheet edits.

The map uses Leaflet 1.9.4 and OpenStreetMap tiles with attribution. Review tile-provider suitability for production traffic. Hall’s Corner is marked coming soon; confirm Madras ZIP and Senoia telephone before supplying or changing them.

Mobile/touch map gestures default off to allow normal page scrolling. The toggle explicitly enables them, and leaving the map disables them again. Selecting a store from the mobile list opens its details inline, without moving the page. For an initial-script outage, retain a native Squarespace link to https://www.shopfraziers.com/contact outside this code block.

The follow-up release fixes mobile map dimensions, disables animated touch recentering and inertia, and ignores resize notifications that do not change map dimensions.
