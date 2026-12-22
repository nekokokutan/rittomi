<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="media/logo-dark.svg">
    <img src="media/logo-light.svg" alt="Rittomi" height="64">
  </picture>
</p>

<h3 align="center">You live. It keeps up.</h3>

<p align="center">
  Your VTuber live in OBS. It follows your mouse or webcam, moves its mouth when you talk<br>
  and reacts to your Twitch and YouTube chat: emotes, subs, bits and Super Chats fall on its head.
</p>

<p align="center">
  <a href="https://7zone.com.br/rittomi"><img src="media/try.png" alt="Try Rittomi in your browser, nothing to install" height="84"></a>
  &nbsp;
  <a href="../../releases/latest"><img src="media/download.png" alt="Download Rittomi" height="84"></a>
</p>

<p align="center"><sub>Windows may show a blue "protected your PC" screen, because the installer has no paid signature yet.<br>Click <b>More info → Run anyway</b>, or <a href="#-is-it-safe">check the file first</a>.</sub></p>

<table>
<tr>
<td width="50%" valign="top">

**Rittomi** · about 130 MB

**For going live.** Your character in OBS, moving with you and your chat. No character yet? It comes with an example.

Get **[Rittomi-Live-Setup](../../releases/latest)**

</td>
<td width="50%" valign="top">

**Rittomi Studio** · about 182 MB

**For making the character.** Turns your PSD drawing into one that moves, ready to open in Rittomi.

Get **[Rittomi-Studio-Setup](../../releases/latest)**

</td>
</tr>
</table>

<p align="center">
  <a href="https://7zone.com.br/help">Help</a> ·
  <a href="#-which-file-do-i-download">Which file do I download?</a> ·
  <a href="../../releases/latest">All downloads</a> ·
  <a href="CHANGELOG.md">What changed</a>
</p>

<p align="center"><img src="media/live-obs-2.gif" alt="Live in OBS: your character on top of the game, with no background" width="100%"></p>
<p align="center"><img src="media/live-idle-2.gif" alt="Asleep until OBS calls: open OBS and your character shows up, close it and Rittomi goes back to sleep" width="100%"></p>
<p align="center"><img src="media/live-app-015.gif" alt="Expressions, one click: the character goes from neutral to happy, then angry" width="100%"></p>
<p align="center"><sub>Lazy is the character in these clips: art by Cherry The Huskie, rig by Neko_Kokutan. Some reaction names are in Portuguese because they come from his file, yours will have your own names. In the OBS clip, the wait before it goes back to sleep is cut short.<br>Game: <a href="https://redeclipse.net">Red Eclipse</a>, free and open source, <a href="https://creativecommons.org/licenses/by-sa/4.0/">CC BY-SA</a>.</sub></p>

<p align="center"><img src="media/highlights-011.png" alt="Light on your PC, starts with Windows, copy paste done in OBS, lip-sync, mouse or webcam, keys work in-game, chat reactions, effects, updates itself, account is optional, English and Portuguese, free" width="100%"></p>
<p align="center"><sub>CPU and memory measured on our own PC with Lazy. Your numbers will vary.</sub></p>

<br>

## ✦ Rittomi Studio

Your drawing goes in still. It comes out alive. Studio is the app that animates your character: hair and ears that sway, a head that turns like it's 3D (that's the "2.5D"), and a Test button to try it with your mouse before going live. All you need is your drawing as a PSD (a layered Photoshop file), with eyes, mouth, ears and hair on separate layers.

<p align="center"><img src="media/studio-psd-2.gif" alt="Your PSD, alive: open it, click Head on webcam, then test the head turn with your mouse" width="100%"></p>
<p align="center"><img src="media/studio-hair-015.gif" alt="Hair that swings: pick the Bones tool, click along the hair, then test it with the mouse" width="100%"></p>
<p align="center"><sub>In the hair clip, Studio is in Portuguese. It comes in English too. Lazy: art by Cherry The Huskie, rig by Neko_Kokutan.</sub></p>


## ✦ Which file do I download?

Open **[Releases](../../releases/latest)** and pick by what you want to do:

- **`Rittomi-Live-Setup-….exe`** (about 130 MB) → **Rittomi**, the app you use on stream.
- **`Rittomi-Studio-Setup-….exe`** (about 182 MB) → **Rittomi Studio**, the app that turns your PSD into a moving character.

The installer asks your language first, and the app opens in it. **Already installed?** Run it again to pick **Repair**, **Clean install** (erases settings and login) or **Uninstall**. Your characters, projects, Auto-Save and 7ZONE account always stay.

Already have a character file (`.v7z`)? You only need **Rittomi**. Both are free.

**No character yet?** Rittomi has a built-in example to play with: click **See the example** the first time you open it. To go live as your own character, make one in Studio, or open the `.v7z` file your artist made there.

**Needs:** Windows 10 or 11 (64-bit) and [OBS Studio](https://obsproject.com), the free streaming app. A mic makes the mouth move. A webcam is optional.

**Not sure what an option does?** Rest the mouse on it, or click and hold, and a short note tells you.

## ✦ Get it into OBS

1. In Rittomi, open your character, then go to the **OBS** menu and copy the link.
2. In OBS, under **Sources**, click **+** and pick **Browser**.
3. Paste the link in **URL** and use the size Rittomi shows. Your character shows up with a transparent background, on top of your game.

## ✦ Is it safe?

- **Who makes it:** Neko_Kokutan, at 7ZONE. It's free but closed source, so the code isn't here. You can [try it in your browser](https://7zone.com.br/rittomi) before installing anything.
- **Webcam and mic:** both are processed on your PC. Your video and voice are never uploaded. The webcam only turns on when you click to use it. Face tracking works offline: since 0.1.0 the face model comes with the app, so it doesn't contact Google.
- **Chat and OBS:** no account needed. Twitch chat is read anonymously and YouTube chat through a window in the app. Only if you use Twitch channel point rewards by name, you log in once in a Twitch window. OBS gets your character from a link that only works on your own PC.
- **7ZONE account (optional):** sign in with a code sent to your email, no password, and your settings come with you to another PC, for Rittomi and Studio. They're locked on your PC before they're uploaded, and not even we can read them. Your characters never go. Save your recovery code: without it, or another signed-in PC, that copy can't be recovered.
- **Send feedback:** it's in the account bubble. Your message goes through our server to our public Discord channel, without your name or email.
- **Keys:** in-game shortcuts only check the keys you picked. It doesn't record what you type.
- **Updates:** it checks GitHub for new versions, downloads them from this page's Releases and only accepts a new version that has our signature and the right SHA-256 (the file's fingerprint). **Update now** does it all in one click and opens the app again. It never updates while OBS is showing your character, and if an install fails, the version you had comes back. Prefer to be asked first? Turn off **Update automatically** in the settings.
- **Your data:** what each app keeps, what goes online and how to delete it, in plain words, is in [Privacy](PRIVACY.md#rittomi-and-rittomi-studio).

> [!CAUTION]
> **Windows may say this app could be a virus. It isn't.** The installer just doesn't have a paid Windows signature yet, so SmartScreen shows a blue "Windows protected your PC" screen.
>
> To open it, click **More info → Run anyway**. Want to check your file first? Its SHA-256 is next to the download on the [release page](../../releases/latest). In PowerShell, run `Get-FileHash` on the file and compare.

<details>
<summary><b>🇧🇷 Em português</b></summary>
<br>

O **Rittomi** põe seu personagem ao vivo no OBS: ele segue o mouse ou a webcam, mexe a boca quando você fala e reage ao chat. O **Rittomi Studio** transforma seu desenho em PSD nesse personagem. Os dois são grátis, em português, para Windows 10 e 11.

**[Testar no navegador](https://7zone.com.br/rittomi)** · **[Baixar](../../releases/latest)** · **[Ajuda](https://7zone.com.br/rittomi/ajuda)**

</details>

## ✦ Come say hi

Found a bug? Got an idea for Rittomi? Need a hand? Use **Send feedback** in the app, or tell us on the **[7ZONE Discord](https://dc.7zone.com.br)**. English and Portuguese are both fine.

## ✦ Our other apps

<p align="center">
<a href="https://github.com/nekokokutan/ae-plugins"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nekokokutan/nekokokutan/main/media/apps/ae-plugins-dark.png"><img src="https://raw.githubusercontent.com/nekokokutan/nekokokutan/main/media/apps/ae-plugins-light.png" width="96" alt="AE plug-ins"></picture></a>
<a href="https://github.com/nekokokutan/nexus"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nekokokutan/nekokokutan/main/media/apps/nexus-dark.png"><img src="https://raw.githubusercontent.com/nekokokutan/nekokokutan/main/media/apps/nexus-light.png" width="96" alt="Nexus"></picture></a>
<a href="https://github.com/nekokokutan/flare"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nekokokutan/nekokokutan/main/media/apps/vigia-dark.png"><img src="https://raw.githubusercontent.com/nekokokutan/nekokokutan/main/media/apps/vigia-light.png" width="96" alt="Flare"></picture></a>
<a href="https://github.com/nekokokutan/nowbar"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nekokokutan/nekokokutan/main/media/apps/7-widget-dark.png"><img src="https://raw.githubusercontent.com/nekokokutan/nekokokutan/main/media/apps/7-widget-light.png" width="96" alt="Nowbar"></picture></a>
<a href="https://github.com/nekokokutan/whisk"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nekokokutan/nekokokutan/main/media/apps/whisk-dark.png"><img src="https://raw.githubusercontent.com/nekokokutan/nekokokutan/main/media/apps/whisk-light.png" width="96" alt="Whisk"></picture></a>
<a href="https://github.com/nekokokutan/tikko"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nekokokutan/nekokokutan/main/media/apps/tikko-dark.png"><img src="https://raw.githubusercontent.com/nekokokutan/nekokokutan/main/media/apps/tikko-light.png" width="96" alt="Tikko"></picture></a>
<a href="https://github.com/nekokokutan/flow"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nekokokutan/nekokokutan/main/media/apps/7zone-bot-dark.png"><img src="https://raw.githubusercontent.com/nekokokutan/nekokokutan/main/media/apps/7zone-bot-light.png" width="96" alt="Flow"></picture></a>
</p>

---

<p><sub>Clips recorded from the real app.</sub></p>
<p><sub>The source code is not in this repository. This page only hosts the downloads. © 7ZONE.</sub></p>
