# Saraf Nahian & Manucheher Tahmid Shafi — Wedding Invitation

A bilingual (English/Bengali), mobile-first wedding invitation built with Next.js, Framer Motion and Tailwind CSS. Ready to deploy on Vercel.

## Run locally

1. Install Node.js 18.17+.
2. In this folder run `npm install`.
3. Run `npm run dev` and open http://localhost:3000.

## Deploy to Vercel

1. Create a GitHub repository and upload this project.
2. Import the repository at https://vercel.com/new.
3. Keep the default Next.js build settings and deploy.
4. Update `metadataBase` in `app/layout.tsx` to your final Vercel/custom domain so WhatsApp link previews use the correct canonical URL.

## Add couple photos

Replace the `PhotoFrame` placeholders in `app/page.tsx` with image elements using your chosen files. Recommended: add optimized portrait images under `public/images/` and use `/images/bride.jpg` and `/images/groom.jpg`. Suggested portrait ratio: 4:5.

## Add AI-generated background music

Place your licensed/owned MP3 at `public/audio/wedding-theme.mp3`. The player is already wired to this path. The audio starts only after the visitor taps Open Invitation (or the Music control), because mobile browsers block unsolicited autoplay.

## Update before publishing

- Verify the venue's exact Google Maps pin and replace the current search URL if you have a direct pin link.
- The RSVP button currently opens WhatsApp to +8801769004027 with a prefilled confirmation message. No guest data is stored by this static site.
- Check the Google Calendar event time and duration against the final programme.
- Replace the example `metadataBase` URL in `app/layout.tsx` after deployment.
- Add final couple photographs and the AI music file.
- Review Bengali typography on the actual devices used by family guests.

## Event data

Gaye Holud: Thursday, 25 March 2027, 6:30 PM.
Nikkah/Wedding: Friday, 26 March 2027, 7:00 PM.
Venue: Golf Garden, Army Golf Club, Airport Road, Dhaka.
