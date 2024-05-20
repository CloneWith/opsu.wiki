# Frequently Asked Questions

Here are some common questions opsu! players may ask. Feel free to add new ones below at any time!

## Beatmaps

### What beatmaps are supported?

opsu! currently support *only* osu!standard mode beatmaps. So maps of other modes won't appear in the song selection screen.

For Aspire maps, I've attempted to prevent some uncritical errors from showing up. If opsu! crashes, please create a discussion thread with the log and beatmap link attached.

### I can't download beatmaps!

opsu! use beatmap *mirrors* to download beatmaps in-game. So when the beatmap download list indicates an error:

- Check your Internet connection. And make sure the `OpenJDK Runtime Library` (depending on your version of JRE, the name may vary) application is whitelisted by the system firewall.
- Switch to other mirrors using the dropdown menu. Currently we have four or five mirrors at your choice.
- Download beatmaps manually.

## Skinning

### My skin seems weird!

Due to the image applying mechanisms of opsu!, the behavior and interface might be different from osu!.

As far as I know, opsu! uses an old version of skin, so some of the elements (like hit object animations) won't work properly.

I've planned to fix this later, so just wait 😉 

## About

### Is this repo relevant to others?

This repository is originally a *fork* of [itdelatrisu/opsu](https://github.com/itdelatrisu/opsu). Around November 2023, I decided to make some changes to it and at that time created this fork.

But later I asked to detach the fork because:

- The `Contribute` button is annoying. It makes my pull requests defaulted to the upstream, and is annoying when I open PRs across branches.
- My opsu! has changed a lot, including skin elements and mirrors, plus dependencies.
- I'm not sure if the original author is going to maintain their repo.

So here comes **CloneWith/opsu**!

### Are you going to add new features?

The answer is bound to be *yes* for at least a few years, for my interest in opsu! itself and also the demand to get along with the LWJGL framework.

This repo is independently maintained by myself currently, and I have a lot to do (both online and offline). So new features may be added slowly.

You can take a look at the [issues list](https://github.com/clonewith/opsu/issues) for scheduled development.

### You said to migrate it to LWJGL3!

Yes I've said that before. 😃 That's because some of opsu!'s dependencies are outdated (compared to new versions of Java).

I'm planning a full cleanup and rewrite of the basic framework, to unite module usage and improve playing experience. It's still on my backlog, refer to [#21](https://github.com/clonewith/opsu/issues/21) for details.

### Can I play this on Android/iOS devices?

I'm sorry but currently I don't provide support for mobile devices. You can still use other forks (like fluddokt/opsu).

Support for mobile devices may be implemented in the next iteration of opsu!, see above.

## Platform specific

Nearly all of these questions are found from itdelatrisu/opsu and fluddokt/opsu (the Android port). They can help solve part of your existing problems.

### Android

#### I can't play opsu! The screen is blankly white!

Android ports of opsu! target at older versions of Android and need you to give permissions:

- Storage

Yes that's all! On my Redmi device a permission setting window may appear, and you need to turn the corresponding switch *on*.
