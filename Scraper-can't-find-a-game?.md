If you've scraped one of your systems and there have been games not found by the scraper (Hash Not Found), check whether the game is on [thegamesdb.net](www.thegamesdb.net). If it is, then the best way to get these games added to the database is to run the scraper again, adding the flag:

    -missing file

If you're using a Raspberry Pi and you'd have hundreds of games to scrape again, either move those that you know are missing to a separate folder to scrape and/or use the following command to speed things up:

    cd /ROM DIRECTORY
    scraper -thumb_only -missing file -workers 4

What this does is downloads only the thumbnail (if not already done so when you last scraped), uses all 4 cores and most important creates a file containing the hashes of the 'missing' games. This file will be called **file** and should be in the same directory your roms. Once you have this file, upload it to your favourite file-sharing website and [post the link in this Issue (20)](https://github.com/sselph/scraper/issues/20) .
