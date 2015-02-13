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

#### 1.21
(17 October 2014)
* Fixed an error with xdg_check() function.

#### 1.30 (courtesy of [etam](https://github.com/etam))
(3 January 2015)
* read_flags now uses cases instead of if and else statements.
* strings are now quoted.
* cp -a is used instead of cp -r
* global and local variables sorted
* [other various enhancements](https://github.com/Tux1c/LGSO/pull/8).

#### 1.40
(9 February 2015)
* Fixed an error with xdg_check() function.
* Finished restore() function.
* Added --help and --version.
* Other small fixes.


#### 1.41
(13 February 2015)
* Restore() now untars the latest backup

## Games list
#### 8th October 2014
* 3089
* 7 Days to Die
* Blade of Destiny
* Planet Explorers

#### 17th October 2014 (courtesy of [iensensama](http://www.gamingonlinux.com/profiles/1851/) from GOL)
* Amnesia
* And Yet It Moves
* Anomaly 2
* Bards Tale
* Blockstorm
* Borderlands 2
* Bridge Constructor
* Broken Sword 2
* Capsized
* Cave Story +
* Defenders Quest
* Don't Move
* Dungeon of Dredmor
* Dust: An Elysian Tail
* Eets 2
* Fester Mudd
* Fez
* Floating Point
* Gateways
* GunPoint
* Hammer Fight
* Hoard
* Iesabel
* Inescapable
* Intrusion 2
* Ittle Dew
* Kairo
* Killing Floor
* Legend of Dungeon
* Legends of Aethereus
* Level 22
* LYNE
* Mark of the Ninja
* Paranautical Activity
* Perfection
* Project Night
* Rocket Birds
* Runner 2
* Rust
* Solar 2
* Surgeon Simulator
* Sword of the Stars: The Pit
* Teslagrad
* The Book of Unwritten Tale
* The Journey Down
* The Swapper
* Toki Tori 2 +
* Trine 2
* Type Rider  
  
#### 21st November 2014
* 0 A.D.
* 10,000,000
* 1001 Spikes
* 3079
* A Virus Named Tom
* AaaaaAAaaaAAAaaAAAAaAAAAA!!! for the Awesome
* Always Remember Me
* Amnesia: A Machine for Pigs
* Anna - Extended Edition
* Anodyne
* Anomaly Defenders
* Anomaly Korea
* Anomaly Warzone Earth
* Another World
* Antichamber
* Aquaria
* Arma Tactics
* Atom Zombie Smasher
* Avadon: The Black Fortress
* Awesomenauts
* Bad Hotel
* Baldurs Gate: Enhanced Edition
* Ballpoint Universe: Infinite
* Bastion
* Battle Worlds: Kronos
* Beat Hazard
* Beatbuddy: Tale of the Guardians
* Bionic Dues
* Bit.Trip Beat
* Bit.Trip Presents Runner 2: Future Legend of Rhythm Alien
* Bit.Trip Runner
* Blackwell Convergence
* Blackwell Legacy
* Blackwell Unbound
* Blocks That Matter
* Blueberry Garden
* Borderlands: The Pre-Sequel
* Botanicula
* Braid
* Breach and Clear
* Broken Age
* Broken Sword 5 - The Serpents Curse
* Broken Sword: Shadow of the Templars: Directors Cut
* Brutal Legend
* Card City
* Cargo Commander
* Chocolate Castle
* Cities in Motion
* Cities in Motion 2
* Civilization V
* Closure
* Cogs
* Continue?9876543210
* Costume Quest
* Costume Quest 2
* Crayon Physics Deluxe
* Crusader Kings II
* Cube 2: Sauerbraten
* Cubemen
* Cubemen 2
* Darwinia
* Deadfall Adventures
* Dear Esther
* Defcon
* Democracy 3
* Deponia: The Complete Journey
* Don't Starve
* Door Kickers
* Dreamfall Chapters
* Dungeon Defenders
* Dungeon Hearts
* Dustforce
* Dynamite Jack
* Dysfunctional Systems: Learning to Manage Chaos
* Edge
* Eets Munchies
* Electronic Super Joy
* Electronic Super Joy: Groove City
* English Country Tune
* Escape Goat
* Escape Goat 2
* Eufloria
* Euro Truck Simulator 2
* Europa Universalis IV
* Expeditions: Conquistador
* Faerie Solitaire
* FarSky
* Fieldrunners
* Fieldrunners 2
* Fist Puncher
* Football Manager 2014
* Fortix 2
* Fotonica
* Foul Play
* Fractal: Make Blooms Not War
* Frozen Synapse
* FTL: Faster Than Light
* Full Bore
* Game Dev Tycoon
* Gemini Rue
* Gish
* Glare
* Gods Will Be Watching
* Gone Home
* Gratuitous Space Battles
* Greed Corp
* Guacamelee!
* Guns of Icarus Online
* Hack n Slash
* Heavy Bullets
* Hero Academy
* Hotline Miami
* Insanely Twisted Shadow Planet
* Ironclad Tactics
* Jack Claw
* Jack Lumber
* Jamestown: Legend of the Lost Colony
* Jaspers Journeys
* Jazzpunk
* Journey of a Roach
* Katawa Shoujo
* Kentucky Route Zero
* Knytt Underground
* Legend of Grimrock
* Leisure Suit Larry in the Land of the Lounge Lizards: Reloaded
* Limbo
* Little Inferno
* Low Light Combat
* Luftrausers
* Lugaru
* Luxuria Superbia
* Maia
* Megabyte Punch
* Metal Slug 3
* Minecraft
* MirrorMoon EP
* Monaco
* Montagues Mount
* Mount and Blade: Warband
* MouseCraft
* Multiwinia
* Natural Selection 2
* NightSky
* Nihilumbra
* Oil Rush
* OlliOlli
* OpenTTD
* Organ Trail: Directors Cut
* Osmos
* Overgrowth
* Painkiller: Hell and Damnation
* Papers, Please
* Papo and Yo
* Penny Arcades On the Rain-Slick Precipice of Darkness: Episode One
* Penny Arcades On the Rain-Slick Precipice of Darkness: Episode Two
* Penumbra: Black Plague
* Penumbra: Overture
* PixelJunk Shooter
* Planetary Annihilation
* Postal
* Postal 2
* Prison Architect
* Proteus
* Psychonauts
* Puddle
* Quake Live
* Race the Sun
* Race To Mars
* Receiver
* Red Eclipse
* Red Orchestra: Ostfront 41-45
* Redshirt
* Reus
* Revenge of the Titans
* Risk of Rain
* Rochard
* Rogue Legacy
* Rush
* Rymdkapsel
* Sanctum 2
* Savant - Ascent
* Shadowgrounds
* Shadowgrounds: Survivor
* Shadowrun Returns
* Shank
* Shank 2
* Shatter
* Shipwreck
* Shovel Knight
* Signal Ops
* Skulls of the Shogun
* Skyward Collapse
* Snapshot
* Snuggle Truck
* Soulcaster
* Soulcaster II
* Space Hulk
* Space Pirates and Zombies
* Spacebase DF-9
* SpaceChem
* Spirits
* Splice
* Stacking
* Starseed Pilgrim
* Stealth Bastard Deluxe
* SteamWorld Dig
* Steel Storm: Burning Retribution
* Super Hexagon
* Super Meat Boy
* Super Splatters
* Superbrothers: Sword and Sworcery EP
* Survivor Squad
* Swords and Soldiers
* Symphony
* System Shock 2
* Tales from Space: Mutant Blobs Attack
* Tetrobot and Co.
* The 39 Steps
* The Bards Tale
* The Basement Collection
* The Binding of Isaac: Rebirth
* The Book of Unwritten Tales: The Critter Chronicles
* The Cave
* The Journey Down: Chapter Two
* The Powerpuff Girls: Defenders of Townsville
* The Shivah: Kosher Edition
* The Witcher 2: Assassins of Kings
* Thomas Was Alone
* Ticket to Ride
* Tidalis
* Titan Attacks
* To the Moon
* Toki Tori
* Torchlight
* Tower of Guns
* TowerFall Ascension
* Transistor
* Trine
* Ultratron
* Uplink
* Urban Terror
* Vessel
* Volgarr the Viking
* Voxatron
* VVVVVV
* Waking Mars
* Wargame: European Escalation
* Warsow
* Wasteland
* Wasteland 2
* Waveform
* Wizorb
* Wolfenstein: Enemy Territory
* World of Goo
* World of Padman
* Worms Reloaded
* X3: Terran Conflict
* XCOM: Enemy Unknown
* Xonotic
* Zen Bound 2
* Zen Puzzle Garden  
  
#### 2nd December 2014
* Removed The Basement Collection (Reported by [etam](https://github.com/etam) https://github.com/Tux1c/LGSO/issues/7)