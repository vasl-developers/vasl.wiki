Install your ASL software in the following order:

# Install VASSAL

VASSAL is a board game engine with module adaptations for many different games. ASL is just one of them. So first thing to do is to install the VASSAL boardgame runtime.

Installing VASSAL is straight forward, yet all the guys that work on it are IT professionals, so it's a wee bit more technical than it could be. So first thing to do is download the engine from [vassalengine.org](http://www.vassalengine.org/). Always use the latest version, it'll be good.

After download you need to open the executable for the Installer to start. Install wherever you like. Do also install the delivered JRE since it has been tested well to work with the VASSAL version you're installing.

Previous installations will be autodetected so you can choose if you'd like to keep them. It is a nice feature, that you can have multiple versions running in parallel, but you don't really need that. VASL 6 can transform save and log files from previous versions, so no need to keep old versions.

If you run into problems with installing or running VASSAL have a look at this [page](http://www.vassalengine.org/wiki/Faq_general).

# Advanced configuration

Skip this if you're not a developer.

Install the JRE that is delivered with VASSAL. If you already have a JRE installed somewhere, use this command line in a batch file in order to start VASSAL:

    \bin\java\jdk16\bin\java -jar "C:\Program Files (x86)\VASSAL\lib\Vengine.jar" 

Start VASSAL. The module window will open and show all installed modules. Compatible modules will be loadable, incompatible modules grayed out. If this is your first time running VASSAL, the list will be empty.

Notice that in Help -> Error Log, you can get some information about your installation as well as some possible debugging information. Supply this information when posting a bug report or a problem.

# Download Extensions And Maps

Most boards and extensions are not included in the VASL release. They're frequently updated, more frequently than VASL. The map creators are a different bunch from the VASL or VASSAL developers. So we don't share source, yet. Thus you need to download the maps from a different place. For this you have three choices: 

1. You either synchronize with a Git repository, but for this you will need to install a local Git client and do some minor technical steps. There is a guide for it.
1. Or you [download the entire package](http://vasl-developers.github.io/vasl-boards-extensions/) once and then do manual upgrades every now and then, which takes a lot longer. So if you want to do this, you need to donwload the entire extensions and mapboards collection from GitHub. The bundle is large, so it will take a while to download. Unzip it to a safe place and remember the path. 
1. Grab the maps and overlays from [vasl.info](http://vasl.info/boards.htm). This requires a manual download and unpacking process. Not difficult, to be sure.

Later, in VASL, you can configure directories for mapboards, overlays and extensions.

# Install VASL

The VASL VASSAL module is maintained by the VASL cabal. We maintain this documentation, the source as well as the VASL releases. 

Download VASL 6.0 from [vasl.info](http://vasl.info/download.htm). 

Put the VASL mod file somewhere where you can keep it and remember the path.

Start VASSAL and from the menu select File -> Open Module. Choose the VASL module you just downloaded.

VASSAL will continue to extract image files if it finds any. It won't find any when you haven't configured the path to the mapboards and extensions yet. 

Next up is the configuration of your preferences. In VASL, open File -> Preferences.
* General: Set the board directory to the directory that contains the mapboards that you downloaded.
* General: Enable "Auto-report moves" so your opponent can see what you've been up to.
* Personal: Enter your name and a password. The password is important, since it is used to encrypt your concealed and hidden units. Use the same password across multiple installations in order to see your hidden and concealed units everywhere.
* Extensions: Set the directory from the extensions that you downloaded 
 
Restart VASL. 


# Advanced configuration

Skip this, if you are not a developer.

As a shortcut to run VASL you can use this command line:

    \bin\java\jdk16\bin\java -jar "C:\Program Files (x86)\VASSAL\lib\Vengine.jar" --standalone path/to/vasl.vmod

Now you're all set to play ASL using VASL.
