# chronicallyofftrail.com

Static site for Cloudflare Pages. No build step.

- index.html: the page
- content/videos.json: the list of videos shown in the Videos section (edit with Pages CMS)
- media/: images and videos (keep each file under 25 MB, Cloudflare's per-file limit)
- .pages.yml: settings for Pages CMS (app.pagescms.org), the no-code editor for adding videos
- _headers: caching rules for Cloudflare

Cloudflare Pages settings: Framework preset None, build command empty, output directory /
