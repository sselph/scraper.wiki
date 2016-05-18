
**Location for Master CSV File:**

https://storage.googleapis.com/stevenselph.appspot.com/hash.csv


**Example for Linux to download all known SNES (Platform = 6) hashes:**

`wget https://storage.googleapis.com/stevenselph.appspot.com/hash.csv.gz
zgrep ,6, hash.csv.gz`