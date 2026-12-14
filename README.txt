CHANDU & CHANDANA — WEDDING INVITATION WEBSITE
==============================================

WHAT IS IN THIS FOLDER
  index.html                      Reception + Muhurtham only
  index-with-haldi-sangeet.html   The same site, plus Haldi and Sangeet cards
  photos/                         Festivity scene backdrops and the WhatsApp share image (share.jpg)
  photos/art/                     Roses, marigolds, Ganesha emblem, petals, ornaments, textures
  music/                          The background track (Raga Hamsadhwani loop, about 100 seconds)
  fonts/                          Self-hosted fonts (Great Vibes, Petit Formal Script, Playfair Display, Montserrat)

The two HTML files are identical except for the INVITE block (the events list and the
festivities heading). All artwork and the music were generated for this site; nothing is stock.


HOW TO SEE IT ON YOUR COMPUTER
  Double-click index.html. It opens straight from the folder. No server is needed.


HOW TO PUT IT ONLINE (NETLIFY)
  1. Go to https://app.netlify.com/drop
  2. Drag this whole folder onto the page.
  3. Netlify gives you a link. Share that link.
  Netlify opens index.html first. To send guests the version with Haldi and Sangeet, either
  send the link ending in /index-with-haldi-sangeet.html, or rename that file to index.html
  (and rename the old index.html to something else) before you drag the folder.


WHAT TO EDIT
  Open the HTML file in any text editor (Notepad is fine) and look for:  EDIT HERE
  Everything you might want to change is in that one INVITE = { ... } block:
    - names, closing family line, invitation wording
    - the date lines exactly as they appear on screen
    - the muhurtham timestamp (used by the countdown and calendar files)
    - the main venue, its address and its Google Maps link
    - the festivities heading and the whole events list
  If you change something, change it in both HTML files.

  To swap the script font: near the top of the <style>, change
      --script:"Great Vibes";
  to
      --script:"Petit Formal Script";


THINGS STILL MARKED AS PLACEHOLDERS (search the file for PLACEHOLDER)
  - Google Maps links: none were provided. Until you paste real links into mapsUrl,
    the buttons open a Google Maps search for the address text.
  - End times: none were provided. The calendar files use a guessed length
    ("hours") for each event, only so calendars can show a block of time.
  - In index-with-haldi-sangeet.html, the Haldi and Sangeet entries carry an
    UNCONFIRMED comment so you can find them.


WHATSAPP PREVIEW
  The few lines tagged og: in the <head> must stay as plain text, because WhatsApp does
  not run JavaScript. After the site is live, change
      <meta property="og:image" content="photos/share.jpg">
  to the full address, for example
      <meta property="og:image" content="https://your-site.netlify.app/photos/share.jpg">
  If you change the names or date, update those og: lines too.
