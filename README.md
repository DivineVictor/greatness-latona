# Greatness Latona · The Global MC

Website for Greatness Latona, Global MC and voice artist, Lagos, Nigeria.

- `index.html`: the whole site (no build step)
- `media/`: photos, videos and the voice sample

```
GREATNESS LATONA · WEBSITE
==========================

This folder is the complete website: index.html plus the media folder.
Keep them together. Nothing needs to be installed or built.

PUT IT ONLINE (free, about 5 minutes) with Netlify
---------------------------------------------------
1. Unzip this file on a computer.
2. Go to https://app.netlify.com/drop and create a free account.
3. Drag the unzipped folder (the one containing index.html) onto the page.
4. Netlify gives you a live link like https://something.netlify.app.
   In Site settings > Change site name you can make it
   https://greatnesslatona.netlify.app (if the name is free).

TURN ON THE BOOKING FORM (so enquiries arrive in her inbox)
------------------------------------------------------------
On Netlify the form sends enquiries straight to Greatness. Do this once:
1. In Netlify open the site > Forms > "Enable form detection".
2. Drag the folder in again (Deploys) so Netlify finds the form.
   A form called "booking" now appears under Forms.
3. Forms > Form notifications > Add notification > Email notification,
   and enter latonagreatness3@gmail.com. Every enquiry is then emailed
   to her and also kept in the Netlify dashboard.
4. Send yourself a test enquiry from the live site to check it arrives.
Netlify's free plan includes 100 form submissions a month.

On any other host the form still works: instead of sending directly it
prepares the email for the visitor to send (Copy / Open in email).
If a direct send ever fails, visitors get that same email option.

CONNECT greatnesslatona.com
---------------------------
This copy is already set up for https://greatnesslatona.com (share
preview, Google details, sitemap.xml and robots.txt). Only the domain
itself needs connecting.

Option A, simplest: buy the domain inside Netlify
1. Netlify > Domains > Register a domain > greatnesslatona.com.
2. Add it to this site when Netlify asks. DNS and HTTPS are done for you.

Option B: the domain is bought elsewhere (Namecheap, Porkbun,
Cloudflare, GoDaddy, Whogohost...)
1. Netlify: open the site > Domain management > Add a domain >
   greatnesslatona.com.
2. At the registrar's DNS settings, add these two records
   (delete any existing A record for @ and CNAME for www first):
     Type A      Host @     Value 75.2.60.5
     Type CNAME  Host www   Value <your-site-name>.netlify.app
   (Or follow the exact records Netlify shows, if they differ.)
3. Wait for DNS to update (minutes to a few hours). Netlify then turns
   on HTTPS automatically. In Domain management, make
   greatnesslatona.com the primary domain so www redirects to it.

AFTER IT IS LIVE: GET FOUND ON GOOGLE
-------------------------------------
1. Go to https://search.google.com/search-console and add the property
   greatnesslatona.com (Domain). Verify by adding the TXT record Google
   gives you at the registrar (or in Netlify DNS).
2. Sitemaps > enter sitemap.xml > Submit.
3. URL inspection > https://greatnesslatona.com/ > Request indexing.
4. Check the share preview: paste the link into a WhatsApp chat, or use
   https://www.opengraph.xyz to see the picture and title.
Also add the link to her Instagram bio and LinkedIn profile.

UPDATING THE SITE LATER
-----------------------
Edit index.html (or replace files in media), then in Netlify open the
site > Deploys and drag the folder in again.

Other hosts that work the same way: Cloudflare Pages, Vercel,
GitHub Pages, or any ordinary web hosting (upload via File Manager / FTP
into public_html).
```
