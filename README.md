# AquaWare website

The live site of www.aquaware.nl: a static website in Dutch (/) and English (/en/).

- `public/` holds the finished pages, styles, scripts, images and data, served as they are.
- `vercel.json` tells Vercel there is nothing to install or build, serves `public/`, forwards the old addresses to the
  new pages and sets the security and cache headers.

The pages are generated from the website's source project; change them there and replace `public/` with a new build.
