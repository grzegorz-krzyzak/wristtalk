---
layout: home-page
title: WristTalk
heading: WristTalk - voice assistant for Home Assistant on your Garmin watch
permalink: /
---

**Talk to Home Assistant from your Garmin watch.**

{% comment %} The video as its thumbnail, kept here, linking to YouTube - not an embedded player: the pages load
nothing from other sites (the privacy policy) {% endcomment %}
<p class="demo-video">
<a href="https://www.youtube.com/watch?v=AdsfpHO5YB4"><img src="assets/demo-video.jpg" width="1280" height="720"
alt="WristTalk - voice assistant for Home Assistant on your Garmin watch (fēnix 8 demo)"></a>
</p>

[Watch the demo on YouTube](https://www.youtube.com/watch?v=AdsfpHO5YB4) (1:13), on the
[WristTalk channel](https://www.youtube.com/@WristTalk-App).

## How it works

1. Press START and say a command.
2. Your Home Assistant understands it and acts.
3. The watch shows the reply and speaks it.

## On the watch

<p>
<img src="assets/screenshots/1-pairing.png" width="220" height="220" alt="Pairing: the code to type in Home Assistant">
<img src="assets/screenshots/2-start.png" width="220" height="220" alt="Press START to speak">
<img src="assets/screenshots/3-listening.png" width="220" height="220" alt="Listening to a new command">
<img src="assets/screenshots/4-thinking.png" width="220" height="220" alt="The command sent, the assistant thinking">
<img src="assets/screenshots/5-replying.png" width="220" height="220" alt="The reply, shown and spoken">
</p>

Pair the watch once with a code you type in Home Assistant. Press START, say a command, and read
the reply in a chat view - long conversations scroll with a finger or the buttons.

## What you need

- Home Assistant 2026.12 or newer with Assist, reachable over HTTPS (for example with Home Assistant Link).
- A Garmin watch with a microphone and a speaker - the store page lists the ones it installs on. Every
  watch in the list was tested on a real one - by me or by a user - or has the same hardware and screen as one that was.
  Not sure about your watch, or it is not on the list? Try [WristTalk Checker](https://apps.garmin.com/apps/6a4e1490-8c7e-463a-93f1-5cbbcb0770bc) - a free one-minute check whether your watch can run WristTalk.
- Your phone with Garmin Connect nearby: the watch talks to Home Assistant through it.

## Get it

| What you need | What to do |
|---|---|
| **Home Assistant integration** - [ha-wristtalk](https://github.com/grzegorz-krzyzak/ha-wristtalk#readme) | Install it first, from the Marketplace in Home Assistant, or with [HACS](https://hacs.xyz/) |
| **Watch app** - [garmin-wristtalk](https://github.com/grzegorz-krzyzak/garmin-wristtalk#readme) | From the [Connect IQ store](https://apps.garmin.com/apps/515ad521-de52-4de0-b7f5-00ec036d4914) - in the Connect IQ app on the phone, search for WristTalk |

Not sure your watch can run it? **WristTalk Checker** - [garmin-wristtalk-checker](https://github.com/grzegorz-krzyzak/garmin-wristtalk-checker#readme) - checks it in a minute; from the [Connect IQ store](https://apps.garmin.com/apps/6a4e1490-8c7e-463a-93f1-5cbbcb0770bc).

## Help

How to set it up, what the buttons and the settings do: [Help](help/).

## Privacy

Your voice goes only to your own Home Assistant. Read the [privacy policy](privacy/).

## Support

WristTalk is free. If it is useful to you, you can support it on [GitHub Sponsors](https://github.com/sponsors/grzegorz-krzyzak).
