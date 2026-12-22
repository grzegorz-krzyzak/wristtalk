---
layout: page
title: Privacy Policy
description: What WristTalk, the voice assistant for Home Assistant on your Garmin watch, does with your voice and data - it goes only to your own Home Assistant.
permalink: /privacy/
---

*Effective date: 2026-12-22.*

- [About](#about)
- [In short](#in-short)
- [What the watch app handles](#what-the-watch-app-handles)
- [How the data travels](#how-the-data-travels)
- [In your Home Assistant](#in-your-home-assistant)
- [Your rights](#your-rights)
- [Sharing](#sharing)
- [WristTalk Checker](#wristtalk-checker)
- [This website](#this-website)
- [Support (GitHub Sponsors)](#support-github-sponsors)
- [Children](#children)
- [Changes and contact](#changes-and-contact)

## About

WristTalk is a voice assistant for [Home Assistant](https://www.home-assistant.io/) on a [Garmin](https://www.garmin.com/) watch. It has two parts:

- the **[WristTalk watch app](https://github.com/grzegorz-krzyzak/garmin-wristtalk#readme)** ([Connect IQ](https://developer.garmin.com/connect-iq/)), on your Garmin watch;
- the **[WristTalk integration](https://github.com/grzegorz-krzyzak/ha-wristtalk#readme)**, which you install in your own Home Assistant.

WristTalk is made by me, Grzegorz Krzyżak.

## In short

- Your voice, what you say and the replies go **only to your own Home Assistant**, at the address you
  set. I run no server, and **neither I nor any other person or company** receives your data from
  WristTalk. (The only exception: photos you choose to e-mail from WristTalk Checker - see
  [WristTalk Checker](#wristtalk-checker).)
- No analytics, no advertising, no tracking, no accounts.
- What happens to your voice in Home Assistant depends on the [Assist](https://www.home-assistant.io/voice_control/) pipeline **you** chose (for
  example the speech-to-text, conversation agent and text-to-speech services you set up there).

## What the watch app handles

| Data | What for | Where it goes | How long |
|---|---|---|---|
| Your voice while you give a command (Ogg/Opus audio) | your command | your Home Assistant | the watch keeps it only for the command in progress |
| The recognised command and the reply (text and audio) | to show and play the reply | received from your Home Assistant | on screen until the app closes; not stored |
| Pairing key | to prove the watch to your Home Assistant | stored on the watch; Home Assistant stores only a hash of it | until you pair again or remove the app |
| Home Assistant address and the app's settings | to reach your Home Assistant, your preferences | stored on the watch; edited in the Connect IQ app on your phone, which passes them to the watch | until you change them or remove the app |
| The timing of each request of a command: the ms since you pressed START, the watch's clock time, how long its previous request took | to help with the watch's diagnostics | your Home Assistant, with the request | not kept by the watch; see "In your Home Assistant" |
| A watch identifier, the watch model and the app version | to tell your watches apart when pairing; the app version also to check that the watch and the integration fit | the identifier and the model sent to your Home Assistant at pairing; the app version with every request | kept in Home Assistant with the watch |
{: .data-table}

The watch identifier is the one Connect IQ gives each app on each watch; it is not your Garmin
account and it differs between apps.

The app records only for a command: when you press START, when you open the app (if "listen as soon
as it opens" is on - the default) and right after a reply (if "keep listening" is on). It stops when
the command ends - the watch shows its own microphone sign meanwhile - and does not listen in the
background.

## How the data travels

Connect IQ apps reach the internet through the **[Garmin Connect](https://connect.garmin.com/) app on your phone**, over
Bluetooth; from the phone the request goes over HTTPS to the address you set (for example your [Home
Assistant Link](https://www.nabucasa.com/) address). [Garmin's privacy policy](https://www.garmin.com/privacy/) covers the Garmin Connect and Connect IQ apps
and the watch - also the app's settings (among them your Home Assistant address), which you edit in the
Connect IQ app and Garmin passes to the watch.

## In your Home Assistant

The [WristTalk integration](https://github.com/grzegorz-krzyzak/ha-wristtalk#readme) runs in your Home Assistant and passes your command to the Assist pipeline
you chose for the watch. WristTalk itself keeps no recordings after a command: the audio and the
reply exist only while the command runs. Your Home Assistant may still keep data according to your
own settings - for example its logs, the conversation history of your agent, debug recordings if
you turned them on, or the events WristTalk fires (a command's start and its timing), which its
recorder keeps like any other - and the speech and AI services in your pipeline process your voice and text
under their own privacy policies. Those are your choices and are outside this app.

For a bug report, the integration offers each watch's **diagnostics** - a file you download yourself
from the watch's device page, or for every watch from the integration's menu: the watch's model, app
version and settings, and how its last 10 commands ended with their timing, kept only in memory. It
holds no command or reply text, no watch identifier and no key, and goes nowhere unless you attach it to a report.

## Your rights

Because your data from WristTalk never reaches me, I hold nothing about you to give you access to,
correct or delete. Everything is in your own Home Assistant and with the providers you chose there -
ask them, or remove it there yourself. If you support WristTalk on GitHub Sponsors, what I see about
that is described under "Support" below; your rights to it (access, correction, and the rest under the
GDPR, as far as the tax law that requires keeping it allows) - ask at
[wristtalk.app@gmail.com](mailto:wristtalk.app@gmail.com). Photos you e-mailed from WristTalk Checker are
the exception: write to [wristtalk.app@gmail.com](mailto:wristtalk.app@gmail.com) and I will delete them.

## Sharing

Neither I nor any other person or company receives, sells or shares your data through WristTalk.
Nothing is sent anywhere except to the address you set - through the Garmin Connect app on your
phone, and from there on to the services you chose in your own Home Assistant. (The one exception:
photos you choose to e-mail from WristTalk Checker - see [WristTalk Checker](#wristtalk-checker).)

## WristTalk Checker

WristTalk Checker is a separate watch app that tests whether a watch can run WristTalk. Its source code:
[garmin-wristtalk-checker](https://github.com/grzegorz-krzyzak/garmin-wristtalk-checker#readme).

- **Your voice.** The test records a few words and plays them back. The recording stays in the watch's
  memory and is deleted right after playback - it is never saved or sent.
- **One web request.** Only if you run the LTE test in "Help us" (on a watch with LTE), the app downloads
  this website's robots.txt over the watch's LTE, to see whether LTE works. It is a public one-line file
  for search engines, at grzegorz-krzyzak.github.io/wristtalk/robots.txt; the request carries nothing about
  you or your watch. This website is hosted on GitHub Pages (see "This website").
- **What stays on the watch.** While you go through "Help us", the app keeps the test result - the verdict,
  the LTE result, your answer about the inReach plan and the date - so you can leave and come back. It is
  deleted when you finish "Help us", when you choose not to continue it, when you start a new test, or when
  you remove the app.
- **Photos you send.** "Help us" asks you to photograph a few screens and e-mail them to
  [wristtalk.app@gmail.com](mailto:wristtalk.app@gmail.com). Only if you do, I receive the photos and your
  e-mail address. I use them only to bring WristTalk to more watches and share them with no one. To have
  them deleted, write to the same address.

## This website

This website is hosted on GitHub Pages; GitHub may log visitors' IP addresses - see the
[GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).
The pages load nothing from other sites (no fonts, scripts or images from elsewhere) and use no
cookies.

## Support (GitHub Sponsors)

WristTalk is free; supporting it is voluntary and gives nothing in return. Support goes through GitHub
Sponsors, run by GitHub, Inc., with payments processed by Stripe - the watch app and the integration send
nothing for it. I see what GitHub shows to a sponsored account: the sponsor's GitHub account name and the
amount, unless the sponsor chose to sponsor privately, and the payouts. This is used only to settle the
income as Polish tax law requires (legal basis: GDPR Art. 6(1)(c)) and kept as long as that law requires.
What GitHub and Stripe process is covered by their own privacy statements:
[GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement),
[Stripe](https://stripe.com/privacy).

## Children

WristTalk is not directed at children and collects nothing about anyone for me or anyone else.

## Changes and contact

Changes to this policy will be published at this address with a new date.

Privacy questions: [wristtalk.app@gmail.com](mailto:wristtalk.app@gmail.com).

Other questions and bug reports: [ha-wristtalk issues on GitHub](https://github.com/grzegorz-krzyzak/ha-wristtalk/issues)
(public).
