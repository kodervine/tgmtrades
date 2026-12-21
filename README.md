# TGM Trades landing page

Static page. Open `index.html` or deploy the folder to Netlify, Vercel or Cloudflare Pages.

Colors and font come from thegirlsmanual.com theme: #121212, #E88F8F, cream #F1E6D6 (replaces gold, not a TGM color), #FBFBFB, #242833, Inter. Edit tokens in `:root` of `styles.css`.

## Swap before launch
- [x] Checkout links confirmed (weekly $60, monthly $150, quarterly $400)
- [x] Stats filled (150+ members in TGM Trades, 8+ sessions). 1,000+ taught is TGM overall and lives only in the Miyyah bio
- [x] Miyyah photos and bio added (check wording with her)
- [ ] Confirm the support features (starter path, peer mentorship, accountability) match what members get
- [ ] Confirm the invite email wording
- [ ] Get Miyyah's approval on the "$2,000 a month" illustration
- [ ] Confirm trading signals and the TGM Watchlist are included in the $150/$400 plans (not paid add-ons)
- [ ] Confirm members agree to their screenshots/messages being used; keep 'retire me' and +943% screenshots out of ad creative

## Overnight Trading (paused)
Hidden via `data-overnight="off"` on the `<html>` tag in `index.html`. To bring it back, change it to `"on"`. It also needs the Stripe order bump turned back on at checkout.

## Vision board studio (/vision-board)
Self-contained page in `vision-board/index.html` (no build step; works on any static host as `/vision-board`). Visitors pick a theme, tap affirmations, add photos and words, then save a phone or desktop wallpaper image. Theme colours and affirmations are in the `THEMES` and `CATS` constants inside the page script.
