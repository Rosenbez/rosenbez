+++
date = '2026-12-29T08:25:13-05:00'
draft = false
title = '2026 - My Year of the Linux Desktop'
tags = ["homelab", "linux"]
+++

My own "Year of the Linux Desktop" arrived in 2026! I now run linux on all of the computers I own as my main OS. I've settled on [CachyOS](https://cachyos.org) for my desktop and laptop, after playing with a few distros. Do I get to say "i use arch btw" with Cachy? It was so easy to install, I don't think it counts.

My Linux experience goes back a while - I fiddled around with Linux in middle and highschool, but never really got past playing with a live USB. My more regular use started at my current job, where Ubuntu is often the default. For coding at home I had been running wls2, development is just so painful on windows. I had tried a dual-boot setup and found that going back and forth was not worth the hassle.

I wanted to switch to Linux for a while, but gaming held me back. Today though, we have the magic of Steam and Proton! It's hard to express just how amazing Valve's (and all of the other contributors) work on Wine and Proton have been for me, and I hope for the linux community in general. Without them, and the contributions they've made to Linux gaming on platforms like Steam Deck, I'd still be on Windows for sure.

My experience with Cachy has been fastastic. I hadn't used Arch before, or any rolling release distro. I expected more breakages than I've had - with just one major update issue. And in that case, since I went with btrfs and Limeline for the bootloader, rolling the updates back worked great. I just waited a few days for the issues to be fixed, and updated next time without issue.

The stock KDE setup has also been working well for me, coming from mostly Gnome and Ubuntu. Support for my 2 monitors with disparate resolutions is better than on Gnome - though Ubuntu 26.04 seemed to improve that a bit.

The packaging support on Arch/CachyOS is great, and really neat coming from Ubuntu. The Arch and Cachy repos have so much software available, and at recent versions. And for everything else, there's the Arch User Repository - `paru` has been my choice of tool for the AUR. Of course, use the AUR with caution, and check the details of packages you're installing. But it's worked well so far.

It's amazing to see software that I'd normally never expect to be packaged up and available on a package manager through the AUR, like standard Zoom, or a circuit sim tool I've been using [Digital](https://github.com/hneemann/Digital).

Gaming on Cachy has been a joy. I haven't run into any major issue with games that are at least playable on Linux. It's sad to see some hold-outs, though really interesting to also see the approach Epic/Fortnite is taking with requiring a [specific signed kernel](https://wiki.cachyos.org/configuration/easy_anti_cheat/). I don't have enough interest in Fortnite to go through that setup process, but interesting nonetheless.

If you've been curious about giving Linux a try, now is the time! It just works (tm).
