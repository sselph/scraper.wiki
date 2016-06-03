Steven Selph's scraper is the simplest and best way of scraping roms (provided that the systems are supported.) It can be installed and used from the post-setup menu (third selection from top).

**Note:  Before you can use this scraper you have to exit EmulationStation by pressing F4 or quit from the start menu so that the gamelists are created properly. It may take some time for the XML files to build. This will also only work if your roms are located in the local roms folder and not on an external device.**

Once out of EmulationStation, a bash prompt is displayed which will allow us to enter individual commands and run the scraper.

**Note:  If you are remotely running this script you must be logged in with the user "pi" otherwise it will confuse the scraper.  The default password for the "pi" user is "raspberry" both without quotes**
```
sudo /home/pi/RetroPie-Setup/retropie_setup.sh
```


<img width="500" alt="sselph" src="https://cloud.githubusercontent.com/assets/8129878/15624414/5d56d330-2455-11e6-8a6a-850678d58712.png">

- **Scrape All Systems:** This will scrape all the systems the scraper supports

- **Scrape Chosen Systems:** You can choose to only scrape the systems you choose (press the **spacebar** to select each system) and select ok to start scraping.

![systems](https://cloud.githubusercontent.com/assets/10035308/10713183/98a7ad9a-7a70-11e5-8e24-92d9a4a767b8.png)

- **Thumbnails Only:** When enabled it will load lower resolution images to save space (enabled by default).

- **Max Image Width:** Specify the max image width to scrape.

- **Scraper:** Choose which database to scrape from - thegamesdb is default, but when thegamesdb is down you can specify to use OpenVGBD instead.

- **ROM Names:** Choose what name to display. By default the name from the No-Intro data(includes Region) will be used. You can also choose theGamesDB which is what the builtin scraper uses.

- **Gamelist:** Choose to overwrite the existing gamelist.xml or append to it. 

- **Update scraper to the latest version:** This updates the scraper to the latest version.

#### Slow Boot and Shutdown Times

You'll notice after adding lots of ROMs and scraping them that your boot and shutdown time can increase substantially- some solutions to speed up your boot and shutdown times are described [**HERE**](https://github.com/RetroPie/RetroPie-Setup/wiki/FAQ#why-does-shut-down-and-reboot-take-ages)

#### Where are my scraped images and metadata saved?

Once your games have been scraped they will be located in two parts: `Downloaded Images` and `Gamelists`
```
/home/pi/.emulationstation/downloaded_images
or
/opt/retropie/configs/all/emulationstation/downloaded_images
```
and
```
/home/pi/.emulationstation/gamelists
or
/opt/retropie/configs/all/emulationstation/gamelists
```

Both Downloaded Images and Gamelists can also be accessed over [samba shares](https://github.com/retropie/retropie-setup/wiki/First-Installation#samba-shares-needs-an-active-internet-connection)
```
\\retropie\configs\all\emulationstation
```

