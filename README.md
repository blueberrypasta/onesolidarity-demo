# OneSolidarity demo

Site text, news and photos are edited through [Pages CMS](https://app.pagescms.org); changes commit to GitHub and require Netlify Git deployment to publish. Account access and collaborator invitation depend on Pages CMS and GitHub authorization.

Events are read live from the Google Sheet Events tab on each page load; data/events.json is a fallback. Updates may be delayed by Google caching and require a page reload. Do not promise a fixed propagation time.

Run locally with `python3 -m http.server` and open http://localhost:8000.
