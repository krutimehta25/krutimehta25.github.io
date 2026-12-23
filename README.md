# krutimehta25.github.io
Daily Habit Tracker 2027
# 2027 habit tracker, installable version

This folder is the whole app. There is nothing to build.

## Put it on your phone
1. Upload this folder to any static host with https (Netlify Drop, Vercel, Cloudflare Pages or GitHub Pages).
2. Open the address on your phone.
3. iPhone: in Safari, tap Share, then Add to Home Screen. Android: in Chrome, open the menu and tap Install app.

It then opens full screen and works offline.

## Where your data lives
In that browser, on that device (IndexedDB). Two devices do not sync in this version. Move data between them with Back up everything and Restore a backup, under Manage habits.

## Adding cloud sync later
Section 3 of the script in index.html holds storage. Every change goes through Store.change(). A backend needs a write(key, op) function, plus a feed that calls Store.load(collection, docs). The Cloud object there is a working example.
