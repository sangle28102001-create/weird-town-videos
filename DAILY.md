# Daily episode: Weird Town Rules

One new "In this town" episode a day, posted as a Reel to the Facebook Page **Weird Town Rules** through the Windsor.ai connector. Audience: US, English. Narration: espeak-ng (`--voice en-us+f3`).

## 1. Set up
- Clone this repo (push access) and work from its root.
- `apt-get install -y espeak-ng` if `espeak-ng` is missing. Check `google-chrome` (or set `CHROME_PATH`) and `ffmpeg` with libx264.
- `cd tools/in-this-town && npm ci --ignore-scripts --no-audit --no-fund`
- Read `tools/in-this-town/SKILL.md` and `episodes/INDEX.md`.

## 2. Write the episode
- Pick a new impossible town rule. It must not repeat or closely echo any rule in `episodes/INDEX.md`.
- It must be showable with the existing scenes in SKILL.md (pets: frog, fox, lion, penguin, gorilla; foods: apple, banana, carrot, steak, burger; plus timer, coins, reward, pool, flock, rest, gym, clouds, garage, lineup, walk, door).
- Vary each day: lead name, shirt color, which pets and foods appear, the shot order, and the punchline. Don't reuse the previous episode's structure.
- 18 to 30 seconds. First line states the rule in under 3 seconds as the hook. Match each spoken noun to its reveal. 2 to 3 words per second. Numbers written as spoken words.
- The lead (cast 0) is a boy; Grandma is cast 5. The pool/rest lounger shows the lead.
- Save to `episodes/epNN-<slug>/episode.json` (NN = next number, two digits).

## 3. Render and check
- Contact sheet: `node scripts/make.mjs --plan <json> --sheet --out /tmp/sheet.jpg`, then look at it. Fix any line that doesn't match its picture.
- Final: `node scripts/make.mjs --plan <json> --voice en-us+f3 --out episodes/epNN-<slug>/<slug>.mp4`
- Verify with ffprobe: 1080x1920, 30 fps, duration matches, audio present. Look at 4 to 5 stills.

## 4. Publish
- Append to `episodes/INDEX.md`: `| NN | rule | slug | date |`. Commit and push to `main`.
- Confirm `https://raw.githubusercontent.com/sangle28102001-create/weird-town-videos/main/episodes/epNN-<slug>/<slug>.mp4` returns HTTP 200.
- Windsor.ai for Social Media: `execute_action` connector `facebook_organic`, account `1434015773136125` (Weird Town Rules), action `create_reel`, params `video_url` = that raw URL, `description` = a short English caption (hook line, one or two sentences, a question to invite comments, 5 to 7 hashtags including #weirdtownrules #inthistown).
- Record the returned post id in INDEX.md, commit, push.

## If something fails
Don't post a broken or unchecked video. Report what failed. Never post to any other Page or account.
