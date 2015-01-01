Even though this is a very simple script, I have decided to write a simple documentation page, for people to learn from, this page will go into each function and explain what it does.  
  
## main()
The main function is, as the name suggests, the main function of LGSO.  
This function gets executed as the script starts running, and manages the whole script, while executing different functions and dealing with their return values.  
  
**Gets:** Flags.  
**Returns:** 0 on succes, 1 on fail.  
  
## check_update()
This function simply gets a numerical value - the latest version of LGSO (which is fetched from [here](https://raw.githubusercontent.com/Tux1c/Tux1c.github.io/master/projfiles/lgso/version.txt)) and alerts the user if a newer version is available, and gives instructions on where to update.  
  
## check_XDG() 
This function checks if the user had set an XDG_DATA_HOME variable, and replaces $HOME/local/games with the path that is set in XDG_DATA_HOME.  
  
## read_flags()
This function simply handles the flags that the user had set, and applies the changes, if needed.  
  
**Gets:** Flags.  
  
## move_save()
This function is very important, it tries to move the save files to the new location ($NEW_DIR).  
The function later calls _verify_cp_ in order to check its succes.  
  
## verify_cp()
This function simply checks if $NEW_DIR files are similar to those in $OLD_DIR.  
  
**Returns:** 0 on succes (all files are validated), 1 on fail (some files are missing).  
  
## backup()
This function backs up the save game data.  
  
## restore()
This function is incomplete, it should restore user's save game data.  

***

Any recommendations and suggestions for this page would be greatly welcomed.