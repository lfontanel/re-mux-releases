
<p align="center">
<img src="re-mux%20demo.gif" alt="A tour of re-mux: shows, favorites, search, scan and history" width="72%">
</p>

# re-mux

Play podcasts and remote audio URLs in a [Roon](https://roon.app) zone, from a small web page on your
computer.

- Search Apple Podcasts and fyyd for podcasts, and add them with one click.
- Scan a website for podcast feeds and audio files.
- Add podcasts by RSS address, or import your subscriptions as an OPML file from another podcast app.
- Export your subscriptions as an OPML file.
- Mark your favorite shows with a star, to find them under **Favorites**.
- Tag your shows, and filter shows and episodes by one or more tags.
- Browse and filter episodes, then play one in any Roon zone.
- Pause, stop, seek, and skip 15 or 30 seconds from the page.
- Share an episode or a show with a link to its web page.
- See what you've played, and resume where you stopped.
- Play a single audio file from its URL. Live streams may work too, but are less tested.

## Install

re-mux runs on Mac or Linux, on the same network as your Roon Server. Choose where to run it:

- **[On your Roon Server](#on-your-roon-server)**, so that it's always available. This needs a regular
  Linux or Mac computer; Roon's own ROCK and Nucleus don't allow it.
- **[On another computer](#on-another-computer)**, such as your laptop. This is simpler, but re-mux only
  works while that computer is on.

Both need Node 24 or later. If you don't have it, re-mux downloads a private copy from nodejs.org.

### On your Roon Server

1. Open a terminal on the server, for example with `ssh you@your-server`, then install re-mux and start it:

   ```sh
   mkdir -p ~/re-mux && curl -fsSL https://github.com/lfontanel/re-mux-releases/releases/latest/download/re-mux.tar.gz | tar -xz -C ~/re-mux --strip-components=1 && ~/re-mux/re-mux.sh
   ```

2. In Roon, open **Settings → Extensions** and enable **re-mux**.
3. Press Ctrl+C to stop re-mux, then let your other computers and phones use it:

   ```sh
   # Linux
   echo LAN_ACCESS=1 >> ~/.local/share/re-mux/settings.env

   # Mac
   echo LAN_ACCESS=1 >> ~/Library/Application\ Support/re-mux/settings.env
   ```

   re-mux has no login, so **anyone on your home network can then control playback and change your shows**.
   It refuses connections from the internet, but don't forward its port on your router.
4. If the server has a firewall, [open port 3000](#open-the-firewall).
5. Start re-mux in the background, so that it keeps running after you close the terminal:

   ```sh
   nohup ~/re-mux/re-mux.sh > ~/re-mux/re-mux.log 2>&1 &
   ```

6. On any computer or phone at home, open `http://your-server:3000`, using the server's name or IP address.
   Use `http`, not `https`. The addresses that work are listed in `~/re-mux/re-mux.log`.

#### Open the firewall

Replace `192.168.1.0/24` with your own network. On Linux, `ip route` shows it.

**ufw** (Ubuntu, Debian):

```sh
sudo ufw allow from 192.168.1.0/24 to any port 3000 proto tcp
```

**firewalld** (Fedora, RHEL):

```sh
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.1.0/24" port port="3000" protocol="tcp" accept'
sudo firewall-cmd --reload
```

#### Without opening it to your network

To keep re-mux private, skip steps 3 and 4. Connect with `ssh -L 3000:localhost:3000 you@your-server`
whenever you want to use it, and open http://localhost:3000 on your own computer.

### On another computer

1. In a terminal, install re-mux and start it:

   ```sh
   mkdir -p ~/re-mux && curl -fsSL https://github.com/lfontanel/re-mux-releases/releases/latest/download/re-mux.tar.gz | tar -xz -C ~/re-mux --strip-components=1 && ~/re-mux/re-mux.sh
   ```

2. In Roon, open **Settings → Extensions** and enable **re-mux**.
3. On the same computer, open http://localhost:3000 and choose a zone.

Leave the terminal open while you use re-mux, and press Ctrl+C to stop it. To start it again, run
`~/re-mux/re-mux.sh`.

## Using re-mux

re-mux starts with a few shows. Add or remove them under **Shows**, look for more under
**Search**, and find new episodes under **Latest**. To play a single file, use **Play URL**. If you only
have a web page's address, **Scan** looks for feeds and audio there, and on the pages it links to.
**History** lists what you've played, and **Resume** continues where you stopped.

## Stop, restart and update

If re-mux is running in the background:

- **Stop it:** `pkill -f re-mux/src/index.ts`
- **See its messages:** `cat ~/re-mux/re-mux.log`
- **After a reboot:** run the `nohup` command again. It doesn't start by itself.

To update, open **About** and click **Update**, which appears when there's a newer version. re-mux downloads
it, restarts, and keeps running the way you started it. If the new version doesn't start, re-mux goes back to
the one you had. If you turned on home network access, anyone on your network can click Update too.

To update by hand, or from version 0.3.0 or earlier, stop re-mux and run the install command again. It starts
the new version in the terminal; to run that in the background, press Ctrl+C and use the `nohup` command.

## If Roon isn't found

- **On a Mac:** check that your terminal app is allowed under
  **System Settings → Privacy & Security → Local Network**.
- **On the Roon Server itself:** set `ROON_HOST=127.0.0.1` in `settings.env` (see [Your data](#your-data)),
  and restart re-mux.
- **On a different subnet or a VPN:** set `ROON_HOST` in `settings.env` to the address of your Roon
  Server, and restart re-mux.

## Your data

Your shows, Roon authorization and `settings.env` are kept outside the app folder:

- **Mac:** `~/Library/Application Support/re-mux`
- **Linux:** `~/.local/share/re-mux`

Updating doesn't change them. To uninstall, stop re-mux, then delete `~/re-mux` and the folder above.

## Privacy

re-mux has no account, analytics or tracking. Your subscriptions and history stay on the computer it runs on, and
the web page can only be opened from there unless you turn on home network access. re-mux and your browser
contact the sites that host your podcasts to load episodes and artwork, and Roon fetches the audio from
them directly. When you search, re-mux sends what you typed to the directories you chose (Apple Podcasts
and fyyd), and your browser loads the artwork of the shows found.
When you scan a website, re-mux reads its pages and the podcast feeds they link to.
When you open **About**, re-mux asks GitHub for the latest version number, and **Update** downloads it from there.

## Support

Email fine-prod.8z@icloud.com and I'll do my best to help.

If you'd like to support the project, you can
[Venmo me a coffee](https://www.venmo.com/u/Laurent-Fontanel).

## License

re-mux is free to use, at home or inside your business, and you may change your own copy. You may not
resell or redistribute it, changed or not. This is a summary; [LICENSE.md](LICENSE.md) has the actual
terms. Third-party software included with re-mux keeps its own licenses.

re-mux is an independent project, not affiliated with or endorsed by Roon Labs.
