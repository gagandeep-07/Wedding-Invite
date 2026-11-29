# Arooni & Utsav Wedding Invitation

A responsive, single-page wedding invitation built with Next.js and Tailwind CSS, ready to deploy on Vercel.

## Designs

| Route | Theme |
| --- | --- |
| `/royal` | Royal Gold: ivory and gold, classic serif |
| `/botanical` | Botanical Bloom: sage and blush, script headings |
| `/midnight` | Midnight Romance: navy and rose, modern sans |

The home page (`/`) lists all three designs.

Each invitation includes a hero with a live countdown, a love story, celebration events, a venue map link, a photo gallery (placeholders), an RSVP form, and an optional background music player.

## Personalize

1. Edit [lib/config.ts](lib/config.ts). Every value marked `PLACEHOLDER` (date, venue, events, map link, RSVP deadline) needs real details.
2. Add photos to `public/` and replace the gallery placeholders in [components/Invitation.tsx](components/Invitation.tsx).
3. Set `musicUrl` in `lib/config.ts` to an mp3 in `public/` (for example `/song.mp3`) to enable the music player.
4. Personalize for a guest with a query parameter: `/royal?guest=Aunt%20Meera`.

## Run locally

```bash
npm install
npm run dev
```

Open http://localhost:3000.

## RSVP storage

RSVPs are posted to [app/api/rsvp/route.ts](app/api/rsvp/route.ts). If `RSVP_WEBHOOK_URL` is set, each response is forwarded as JSON to that URL. Without it, responses are only logged to the server console.

To save responses to Google Sheets:

1. Create a Google Sheet, then open **Extensions → Apps Script**.
2. Paste the following and deploy it as a web app (**Deploy → New deployment → Web app**, access: Anyone):

   ```javascript
   function doPost(e) {
     const d = JSON.parse(e.postData.contents);
     SpreadsheetApp.getActiveSpreadsheet()
       .getActiveSheet()
       .appendRow([d.receivedAt, d.name, d.attending, d.guests, d.message]);
     return ContentService.createTextOutput("ok");
   }
   ```

3. Copy the web app URL and set it as `RSVP_WEBHOOK_URL` in your environment (`.env.local` locally, or Vercel project settings for production).

## Deploy to Vercel

1. Push this folder to a GitHub repository.
2. Import the repository at [vercel.com/new](https://vercel.com/new) and click **Deploy**.
3. Add `RSVP_WEBHOOK_URL` under **Settings → Environment Variables**, then redeploy.

The invitation is set to `noindex`, so search engines won't list it.
