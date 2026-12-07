# cutwork-post

Posts finished CUTWORK clips to Instagram Reels and TikTok, straight through the official APIs. No paid service.

```
python post.py check                                   what is set up, and the exact addresses to register
python post.py auth instagram                          sign in once
python post.py auth tiktok                             sign in once
python post.py post "C:\path\clip.mp4" --caption "..." post to both
python post.py post clip.mp4 --to tiktok --caption "..."
python post.py history                                 what has been posted
```

A clip already posted to a platform is skipped next time unless you add `--again`.
Every post (and every failure) is written to `posted.jsonl`.

## The posting window (TikTok)

Double-click `run_poster.bat` (or `python poster.py`). It opens http://127.0.0.1:5190 and follows TikTok's
Direct Post rules: it shows the connected account's name, a preview, an editable caption, a privacy choice with no
default, comment/duet/stitch boxes that start unticked (greyed if turned off in TikTok), the commercial content
disclosure, and TikTok's consent wording above the Post button. Use this window for TikTok's review demo video.

Clips posted to TikTok must not carry the CUTWORK watermark: TikTok's rules forbid promotional watermarks or logos.

## Scheduled posts

Queue clips to go out later, by themselves:

```
python post.py schedule install                      turn it on once (a Windows scheduled task, every 15 minutes)
python post.py schedule add clip.mp4 --at "2026-12-08 18:15" --caption "..."
python post.py schedule add a.mp4 b.mp4 c.mp4 --at "2026-12-08 18:15" --every 1d --caption-file captions.json
python post.py schedule list                         what is waiting, posted or failed
python post.py schedule cancel ID                    or: retry ID
python post.py schedule uninstall                    turn it off (the queue is kept)
```

In the posting window, choose **Later, at a time I choose** under *When to post*; the *Scheduled posts* card lists the
queue with a Cancel button, and offers to turn scheduling on if it is off. Times are this computer's local time.
`--caption-file` takes a text file (one caption for all) or a `.json` file of `{"clip file name": "caption"}`.

- The queue lives in `schedule.json`, and every run is written to `schedule.log`.
- One post goes out per run. If the laptop was off, overdue posts follow one every 15 minutes, not all at once.
- The task wakes the laptop from sleep, but the laptop must be on, signed in and online.
- A post that fails is tried again every hour, up to a day after its time, then it is marked failed (`schedule retry ID`).
- Scheduled TikTok posts use the privacy chosen when they were scheduled (`TIKTOK_PRIVACY` by default). Until the
  Direct Post audit passes, the TikTok account itself must be private or every post fails.

## Set up once

Run `python post.py check` first. It prints the two redirect addresses you need below.

### 1. Instagram (about 15 minutes)

1. In the Instagram app: Settings > Account type and tools > **Switch to professional account** (Business or Creator).
2. Go to https://developers.facebook.com/apps, sign in, **Create app**, choose the **Business** type (or the
   "Other" path that lets you add Instagram), and add the **Instagram** product.
3. Open **Instagram > API setup with Instagram login**.
   - Under *Generate access tokens*, **Add account** and add your Instagram account (it becomes a tester, so no
     App Review is needed for your own account).
   - Under *Set up Instagram business login* > *Business login settings*, add the **OAuth redirect URI** that
     `check` printed, e.g. `https://desktop-n7gaq4o.tail9d72f3.ts.net:8443/instagram/callback`.
   - Copy the **Instagram app ID** and **Instagram app secret** (not the Facebook app ID) into `.env`.
4. Run `python post.py auth instagram` and approve in the browser.

Instagram fetches the video from a public address, so while a clip posts it is served from this computer
through Tailscale Funnel on port 8443, at a random one-off path, and the port is closed again afterwards.
The laptop has to be on and connected while posting.

The Instagram sign-in lasts 60 days and renews itself whenever you post in its last month.

### 2. TikTok (about 15 minutes, plus TikTok's review)

1. Go to https://developers.tiktok.com, sign in, **Manage apps > Connect an app**.
2. Platform: **Desktop**. Add the products **Login Kit** and **Content Posting API**, and turn on **Direct Post**.
3. Scopes: `user.info.basic` and `video.publish`.
4. Login Kit redirect URI: `http://localhost:3455/callback/` (exactly, with the final slash).
5. Copy the **Client key** and **Client secret** into `.env`.
6. Run `python post.py auth tiktok` and approve in the browser.

Until TikTok audits the app, posts are private: TikTok accepts only `SELF_ONLY`, and it may require the TikTok
account itself to be private while testing. Ask for the audit in the developer portal (Content Posting API page).
Once approved, set `TIKTOK_PRIVACY=PUBLIC_TO_EVERYONE` in `.env`.

The TikTok sign-in renews itself (access every 2 hours, renewal valid 180 days).

## Video rules

CUTWORK clips (1080x1920, H.264, AAC, 30 fps, under 10 minutes) meet both platforms' rules.
Instagram Reels: MP4/MOV, 3 s to 15 min, up to 300 MB. TikTok: up to 4 GB; the longest clip allowed is shown by
TikTok per account. Instagram allows 100 API posts per 24 hours.

## Files

- `.env`: your keys (never committed)
- `tokens.json`: sign-in tokens (never committed)
- `posted.jsonl`: post history
