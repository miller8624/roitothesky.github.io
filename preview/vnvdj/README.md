# Visions N Vibrations preview

This is a standalone, buildless site. The HTML, stylesheet, typeface and images are local to this directory. Booking links open email or a phone dialer. Upcoming events link to Facebook. Four additional original gallery photos are referenced via Squarespace’s image CDN for this revision; download them into the site directory before the Cloudflare cutover.

After design approval, publish this directory as the site root on Cloudflare Pages. Remove the preview robots tag from index.html in the production copy. Redirect the existing Squarespace paths to their corresponding sections:

| Existing path | Destination |
| --- | --- |
| /schedule | /#events |
| /gallery | /#gallery |
| /equipment | /#gallery |
| /testimonials | /#reviews |
| /contact | /#contact |

Confirm the existing domain mail records before the DNS cutover. The logo, portrait and lighting image are from the original VNVDJ site. The hero image is illustrative.
