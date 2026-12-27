LAVAG AUTO TS — Minimal NFC-ready digital business card

Design:
- Compact, responsive layout for phones and desktop
- Minimal contact actions, social links, map, hours, share and vCard save
- QR code is generated from the current public page URL when hosted over HTTP/HTTPS

NFC:
- After publishing this page to a permanent HTTPS URL, write that exact URL to the NFC tag as an NDEF URL/URI record.
- Do not write the QR image into the NFC tag; NFC should open the same public URL directly.
- Keep the URL stable. If the hosting URL changes, update the NFC tag and QR destination.

Before launch:
1. Deploy LAVAG_AUTO_TS_card.html to public HTTPS hosting.
2. Test the QR with another phone.
3. Program the NFC tag with the published HTTPS URL and test by tapping.
4. Confirm all links and the map pin.
