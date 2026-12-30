# Smokestack

Mastodon, Telegram, WhatsApp and YouTube in one keyboard-friendly Windows program, built for screen
reader users first. Read your timelines, chats and new videos in one window, or from any
program with global hotkeys, the "invisible interface", in the style of TweeseCake and TWBlue.
Smokestack speaks through NVDA, JAWS or Narrator, or Windows voices with no screen reader.
Its sounds are steam trains.

## Download

Go to the Releases section of this page and download one of these:

- **Smokestack-Setup.exe**: installs Smokestack for you, with Start menu shortcuts and an
  optional desktop shortcut. No admin rights needed.
- **Smokestack-Portable.zip**: unzip it anywhere, even a USB stick, and run `Smokestack.exe`.
  Settings and sign-ins stay in the data folder beside it, so treat it like a key ring.

VLC, yt-dlp and the Visual C++ runtime come with both, so there's nothing else to install.
yt-dlp, which plays YouTube audio, updates itself once a day.

From version 2.8.0, Smokestack updates itself too. It checks for a new version when it starts
and twice a day, tells you what's new, and asks before updating. Your settings and accounts are
kept. From 2.8.1 it does this without running any scripts, after Microsoft Defender mistook
2.8.0's update helper for malware. Help, Check for updates checks straight away, and a setting turns the automatic checks off.

Windows may warn that the program is from an unknown publisher, because it isn't signed.
Choose More info, then Run anyway.

## What it does

- **Mastodon**: Home, Mentions, Notifications, Direct messages, Sent and Favourites, plus
  local, federated, hashtags, bookmarks, your lists, post search and conversations. New posts
  arrive the moment they're posted. Reply, boost, quote, favourite, bookmark, vote in polls,
  create polls, edit your own posts, add content warnings and image descriptions, and schedule posts for later
  by typing a time the way you'd say it, like "tomorrow 9am".
- **Telegram**: signs in as you, so you see all your chats, groups and channels. Read, reply,
  forward and delete messages, send files, record and play voice messages, and vote in and
  create polls.
- **WhatsApp**: links as one of your linked devices with a pairing code, so you can read and
  reply to your chats and groups, start new ones, and record and send voice messages. It uses an unofficial library, so a spare
  number is safest (see "Accounts can be banned" below).
- **YouTube**: new uploads from the channels you follow, with no Google sign-in needed. Play a
  video's audio, comment on videos, and hear when someone replies to your comments.
  Import your watch history, Watch later and playlists from Google Takeout, see your playlists
  and liked videos when signed in, search a video's comments, and save any list as a CSV file.
- **Global hotkeys**: four layouts to choose from, including TweeseCake's and Fedra's keys, so
  you can move through items, reply, play media and record voice messages from any program.
- **Media player**: plays voice messages, audio attachments and YouTube audio, with keys to
  pause, skip, change the volume and play faster or slower, from half speed to 3 times speed.
- **Remembers your place** in each timeline and chat between runs.
- **Windows notifications** (optional) for direct messages, mentions, chat messages and
  comments that arrive while you're in another program.

Press F1 in Smokestack for its keyboard shortcuts, and Alt+Windows+H in any program for the
list of global hotkeys.

## Accounts can be banned for using a third-party app

Smokestack is a third-party app. It isn't made or approved by Meta, Telegram, Google or any
Mastodon server. Some services don't allow unofficial apps, or watch them closely, and can limit,
suspend or ban an account that uses one. You use Smokestack at your own risk, and Smokestack
can't get a banned account back.

- **WhatsApp**: the biggest risk. WhatsApp's terms don't allow unofficial apps, and Smokestack
  links through an unofficial library, so Meta can suspend or ban the number. Use a spare number
  if you can.
- **Telegram**: Telegram allows third-party apps through its official API, but it sometimes
  limits or bans accounts it thinks are misusing it, more often new accounts and numbers.
- **YouTube**: following channels needs no sign-in. Playing audio uses yt-dlp, which YouTube's
  terms don't allow, though it doesn't use your account. Commenting uses Google's official API.
- **Mastodon**: apps are welcome, and Smokestack uses the official API. Your server's own rules
  still apply.

## Signing in

Add accounts from the Smokestack menu. Mastodon signs in through your server's web page.
Telegram asks for your own free App api_id and api_hash from my.telegram.org, and Smokestack
walks you through getting them. YouTube needs no sign-in to follow channels; commenting walks
you through a one-time Google setup. Your sign-ins stay on your computer.
