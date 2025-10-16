Atlas works a little differently from other Fediverse apps.  On its own, Atlas is a just small set of HTML and JSON files; there's very little "code" that makes this app run.  Instead, all of the code is compiled into [Emissary](https://github.com/EmissarySocial/emissary).  So here's how to set up Atlas on your own machine:

1. [Install Emissary](#1_install_emissary)
2. [Install Atlas](#2_install_atlas)
3. [Configure Atlas](#3_configure_atlas)


## 1. Install Emissary
Emissary is very simple to install and run: it only requires [MongoDB](https://mongodb.org) (to store information), [FFmpeg](https://ffmpeg.org) (for processing images,audio, and video), and a connection to an SMTP server (to send welcome emails).  Everything else is compiled into a Go executable.

The Emissary website has a [complete guide to installing Emissary](https://emissary.dev/installation) including using a [Docker container](https://emissary.dev/docker) if that's what you're into.

## 2. Install Atlas
To install Atlas on Emissary, run Emissary in setup mode `$go run server.go --setup` to open the server setup console.  

## 3. Configure Atlas

### 3.1 Set up Geolocation

### 3.2 Set up User Signups

### 3.3 Add custom pages