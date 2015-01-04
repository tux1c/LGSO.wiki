LGSO is a simple, lightweight tool to organize your games' save files.  
LGSO will move all of your save data to $HOME/.local/share/games (or, if you set something else by editing the script or using the -d / -dir flag) and create a symlink instead of the original save locations, so games can still read all of the needed data, and all your saves will be stored in the desired location.  

How to use
==========

Simply clone this repo and execute ./lgso.sh.  
There are various additional flags you can use:  
* -b or -backup -> Compresses all of your saves directory into a one tar, which will act as a backup.
* -d or -dir /path/to/dir -> Changes the new save location to the one you have specified (not yet fully implemented).  
* -D or -dry-run -> Doesn't actually run the code but prints the commands it tries to execute.
* -r or -restore -> Restores the backup the script created (not yet implemented).
* -s or -silent -> Suppresses all output.
* -v or -verbose -> Increases output with additional information.
  
# LGSO currently supports 313 games.  