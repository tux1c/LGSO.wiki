## Script
#### Prior to version implementation:
* Initial upload.
* Removed the need to have a local copy of gamelist.txt, will now read from a webpage.

#### 1.0
(7th October 2014)
* Introduced a simple way to check for script updates.
* Moved default dir from /usr/share/games to $HOME/.local/share/games.
* Removed the need for superuser permissions.
* Added -s (or -silent) and -v (or -verbose) flags.
* Added basic -b (or -backup) and -d (or -dir) flags implementation.

#### 1.1
(8th October 2014)
* Added checks to wether the save exists & is not a symlink.
* Various unneeded small comments removed.

#### 1.11
(16 October 2014)
* Added basic support for restore.
* Started adding functions for better readibility

#### 1.2
(16 October 2014)
* Added XDG support. (refer to issue [#4](https://github.com/Tux1c/LGSO/issues/4))
* Added backup function. 
* Made the code more readable. 
* LGSO will now check if it copied the directory succesfully before removing the old one.

## Games list
#### 8th October 2014
* Added 3089
* Added 7 Days to Die
* Added Blade of Destiny
* Added Planet Explorers