Atlas works a little differently from other Fediverse apps.  On its own, Atlas is a just small set of HTML and JSON files; there's very little "code" that makes this app run.  Instead, all of the code is compiled into [Emissary](https://github.com/EmissarySocial/emissary).  So here's how to set up Atlas on your own machine:

1. [Install Emissary](#1_install_emissary)
2. [Install Atlas](#2_install_atlas)
3. [Configure Atlas](#3_configure_atlas)
4. [Connect Federated Search](#4_configure_federated_search)


## 1. Install Emissary
Emissary is very simple to install and run: it only requires [MongoDB](https://mongodb.org) (to store information), [FFmpeg](https://ffmpeg.org) (for processing images,audio, and video), and a connection to an SMTP server (to send welcome emails).  Everything else is compiled into a Go executable.

The Emissary website has a [complete guide to installing Emissary](https://emissary.dev/installation) (with walkthrough videos) including using a [Docker container](https://emissary.dev/docker) if that's what you're into.


## 2. Install Atlas

To install Atlas on Emissary, run Emissary in setup mode `$go run server.go --setup` to open the server setup console.
The setup console should open automatically in a browser window on your machine. Click "Server Settings" in the top navigation bar, then choose the "Packages" tab.  You should see a list of packages (and their locations) that are installed on this Emissary server.

### 2.1 Installing Atlas from Github

You can install the most recent version of Atlas directly from Github.  To do this, click "Add a Row", choose "GIT" as the Adapter type, then enter the following for the location: `https://github.com/EmissarySocial/atlas.git`

On startup, Emissary will load the latest copy of Atlas from the central repository on Github.  This option keeps your Atlas installation fully up-to-date, but it could lead to errors if future versions of Atlas require a newer version of Emissary than you have installed.  

### 2.2 Installing Atlas from your local filesystem

For production systems, a safer option is to install Atlas from your local filesystem.  To do this, download the Atlas source files from Github.  You can download a ZIP archive, or use Git itself to check out the package directly.  Then add Atlas to your Emissary server using the "FILE" adapter, and enter the location of the folder where you saved the Atlas files.


## 3. Configure Atlas

### 3.1 Select the Atlas Theme

Atlas works best using the "Atlas Mobile" theme that is included in the Atlas package.  You should have the opportunity to choose a theme when you first create your website.  To change the website theme after the initial setup, go to `Server Settings` > `General` and click the `Select a Theme` button.

### 3.2 Configure User Signups

When you set up your website, you can choose if you want to allow open signups from anyone on the Internet, or if you want to limit your user base to only people that you know.  Go to the `Server Settings` > `People` page then click the "Edit" button in the "New User Signups" box near the top of the screen.

If you choose **Free Registration** you'll get a box where you can set up a registration form for new users.  While you're on this pop-up, go to the `Rules` tab and set the `Outbox` value to "Atlas Outbox".  This will use the Atlas profile page for all new users who sign up in the system.

If you do not allow open registrations, then you'll need to invite people to this server individually. You can do this from the `System Settings` > `People` page by clicking the "Invite a Person" button near the top left of the screen.  When you set up new users, make sure to set their `Outbox` value to "Atlas Outbox" so that their profiles will work correctly with the Atlas theme.

### 3.3 Set up Geolocation APIs
Atlas uses three separate geolocation APIs to display maps to your website visitors. Each API type supports several provider options. You'll need to select exactly one geocoding provider in each of these categories: Geocode by IP Address, Geocode by Physical Location, and Geo-Search.

To configure geolocation services:
1. Click on your avatar image at the bottom of the screen
2. Click on "Server Settings" in the pop-up menu
3. Click on "External" then "OAuth Services" near the top of the screen

#### 3.3.1 Geocode by IP Address
In order to display the initial map area, Atlas looks up the user's approximate location via their IP address. (Users can opt-in to sharing their precise location, but that is a separate UI detail).

If your service is centered around a fixed point, such as a metro area, then you can set a static starting point for the search map by using the "Static Geocode" provider.  This will let you enter the static latitude/longitude for your community, and will not do any other analysis of your users' IP address locations.

For other uses, you can choose any of the IP Geocoding services.

NOTE: IP Address locations are approximate, and can be easily forged.  For instance, visitors using a VPN will see the maps centered around the location of their VPN provider, and not their actual location.  Similarly, visitors using mobile devices will often see maps around the location for their wireless carrier, and not their actual location.

#### 3.3.2 Geo-Search

When visitors enter a new Placemark, they must enter a location to tag to their record using an autocomplete address box.  This address autocomplete is performed by a geographic search engine.  There are several geo-search providers to choose from, including some that also provide other geocoding services as well.

#### 3.3.3 Geocode by Physical Location

In some situations, visitors may need to locate a single address on the map. You'll need to configure a provider for single-address lookups as well.  Note, that several providers on this list overlap with the list of Geo-Search providers.  If you are using the same provider for each type of geographic search, you must still configure each of these services separately.


### 3.4 Add custom pages

By default, the Atlas theme installs two pages into your website: the `Home` page uses an Atlas search map, and an `About` page is a brief description of the project.  You are free to edit the contents of the "About" page, or to add additional informational pages to the website as needed.  To do this, go to `Server Settings` > `Navigation` and click the `Add an Item` link.  You'll get a list of different pages you can add to the top-level navigation.  We recommend using any of the "Article" flavors, including WYSIWYG, Markdown, or HTML.


## 4. Configure Federated Search

Your Atlas website is up and running, and your users can set up profiles and start posting Placemarks of their own.  Their posts will show up on the home page.  If you are a part of a community of websites, you can use Emissary's "Federated Search" feature to include search results from other community websites as well.  This feature works very similarly to ActivityPub relays, if you're familiar with those.

To subscribe to search results from other websites, go to `Server Settings` > `Search` > `Sources` and enter the Actor URL that you wish to follow.

Similarly, you can go to `Server Settings` > `Search` > `Followers` to see other servers that are following the search results from your server.

Search results are shared between other servers with as little delay as possible, though many varying network conditions may make this slower than a real time stream.