# re-mux

Play podcasts and remote audio URLs in a [Roon](https://roon.app) zone, from a small web page on your
computer.

- Add podcasts by RSS address, or import your subscriptions as an OPML file from another podcast app.
- Browse and filter episodes, then play one in any Roon zone.
- Pause, stop and seek from the page.
- Play a single audio file from its URL. Live streams may work too, but are less tested.

## Download

The first release is in preparation. When it's ready, it will be on the
[Releases](https://github.com/lfontanel/re-mux-releases/releases) page.

You will need a working Roon setup, with the Roon Server on the same network as your computer.

## Getting started

1. Start re-mux.
2. In Roon, open **Settings → Extensions** and enable **re-mux**.
3. Open http://localhost:3000 and choose a zone.
4. Under **Shows**, add a podcast. To play a single file, use **Play URL**.

## If Roon isn't found

- **On a Mac:** check that re-mux, or the terminal app you started it from, is allowed under
  **System Settings → Privacy & Security → Local Network**.
- **On a different subnet or a VPN:** copy `.env.example` to `.env`, set `ROON_HOST` to the address of
  your Roon Server, and restart re-mux.

## Privacy

re-mux has no account, analytics or tracking. Your subscriptions stay on your computer, and the web page
can only be opened from that computer. re-mux and your browser contact the sites that host your podcasts
to load episodes and artwork, and Roon fetches the audio from them directly.

## Support

Email fine-prod.8z@icloud.com and I'll do my best to help.

If you'd like to support the project, you can
[Venmo me a coffee](https://www.venmo.com/u/Laurent-Fontanel).

## License

re-mux is free to use, at home or inside your business, and you may change your own copy. You may not
resell or redistribute it, changed or not. This is a summary; [LICENSE.md](LICENSE.md) has the actual
terms. Third-party software included with re-mux keeps its own licenses.

re-mux is an independent project, not affiliated with or endorsed by Roon Labs.
