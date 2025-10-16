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

### 3.1 Select the Atlas Theme

### 3.2 Configure User Signups

### 3.3 Set up Geolocation
In order to display the initial map area, Atlas looks up the user's approximate location via their IP address. (Users can opt-in to sharing their precise location, but that is a separate UI detail).  To do this, you'll need to connect to one of the supported IP geolocation services.

To configure geolocation services:
1. Click on your avatar image at the bottom of the screen
2. Click on "Server Settings" in the pop-up menu
3. Click on "External" then "OAuth Services" near the top of the screen

#### Free Options for Local Communities
If you are building a website for a local community, or if you expect all of your maps to be centered around the same general area, then you can configure your mapping system to always start at a fixed point.  To do this, choose the "Static Geocoder" and enter the latitude/longitue coordinates that you want to use.

#### Paid Options for Geographically Distributed Communities

This page lists all of the external services that Emissary supports, including several geolocation services that work with IP addresses. Each of these providers has a generous "free" tier that should support small websites. If you are operating a large website, you will need to purchase a paid plan from one of these providers.

### 3.4 Add custom pages