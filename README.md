# Miniatures — landing / deep link fallback

Static site hosted on GitHub Pages, used purely as the web fallback for the
Miniatures Android app's deep links (`https://alberto-navas.github.io/miniatures/post/<id>`
and `.../profile/<username>`). It shows a live preview (fetched read-only from
Supabase) and tries to hand off to the installed app; the actual app source
lives elsewhere and is not part of this repo.

`.well-known/assetlinks.json` currently lists the **debug** keystore's SHA256
fingerprint, since the app isn't signed with a release key yet. Add the
release cert's fingerprint here once the app has one, or Android App Links
verification will stop matching for release builds.
