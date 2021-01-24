## Virtual Handshake-inator Plugin for [Swag|Dag]Badge2021

_****Main code for the impatient: https://github.com/Enderboi/aiko_engine_mp/blob/master/plugins/handshake.py****_

This repo is my fork of Aiko, which includes a little plugin hack to make casual code swapping a bit easier, and of course
and the code for my Virtual Handshake-inator client and server utilising that plugin loader:
   https://twitter.com/Enderboi/status/1352807738707857408  <-- Hardware proof-of-concept. Alas, the Crafts BoF wasn't available to help :(

*You can either clone this repo and update your badge (really just main.py, configuration/main.py and the 'plugins' folder)...
, or follow the steps below to patch your badge with a simple plugin 'system' and then just upload the handshake.py file ;)*

This little project was intended to both..
## 
**a)** serve as an learning experience I could share as an example and tutorial project for hacking the SwagBadge2021. SwagBadge is a wifi-enabled dual-screen electronic badge designed for extensibility - built by the wonderful OHMC teamand supplied to lucky attendees of linux.conf.au Online 2021 (the time LCA was held online, due to the COVID-19 Pandemic). DagBadge is the DIY alternative for those unfortunately unable to receive a pre-assembled badge.

**b)** provide a way to allow attendees to actually physically interact (currently just with me :) safely and remotely. 
The on-badge client provides a slider-based UI to send a command via MQTT with a duration - my badge picks up that
message and triggers a vibration motor attached to an SAO shield. This motor is attached to my hand... which shakes a bit.
And so... ***Virtual Handshakes were born!***

This project was partially inspired as a COVID-19 alternative and sort of antithesis to Leon Wright's Hug Detector badge - as seen in various evolutions at many previous conferences (https://github.com/techman83/been_hugged) :)

- [USAGE - Sending a handshake](#usage---sending-a-handshake)
- [TODO - Receiving a handshake](#todo---receiving-a-handshake)
- [PRE-INSTALL: Using rshell to interact with your badge and upload/edit code](#pre-install--using-rshell-to-interact-with-your-badge-and-upload-edit-code)
- [INSTALLATION: The Plugin 'System'](#installation--the-plugin--system)
- [INSTALLATION: Enabling the Handshake Plugin](#installation--enabling-the-handshake-plugin)

## USAGE - Sending a handshake
  * Enter the System UI by holding the bottom of both touch sliders for ~5 seconds
  * Choose 'Send Handshake' from the menu (use the left slider to scroll up and down, and the bottom-right slider to select)
  * When promped, use the left touch slider to power up your swing- I mean your handshake!
  * Congratulations! You just sent a MQTT message to make a motor attached to my wrist buzz.
  We're best COVID-SAFE IoT-enabled friends now! Hey, can I borrow your car for a few weeks?

## TODO - Receiving a handshake
  * SAO schematic showing how to use a transistor, diode and resistor to switch a small DC motor
  * Some way to specify a different receipient (MQTT target is currently hardcoded in the plugin file)

## PRE-INSTALL: Using rshell to interact with your badge and upload/edit code
You can install rshell with pip on most platforms with a Python environent - '**`pip3 install rshell`**'.

Once installed, you just need to specify your serial port and preferred editor:
  * **`rshell -p /dev/ttyUSB0 --editor vim --buffer-size=30 -a`**  (or editor nano, joe, emacs, whatever)

If you 'cd /pyboard' you will be inside the badges filesystem. You can copy files from your local FS eg:
  * **`cp /home/ender/Code/badge/plugins/handshake.py /pyboard/plugins/`**
A bunch of standard operations like ls, mkdir, rm, cat etc are implemented here.

You can also edit files on the badge directly with eg 'edit configuration/main.py'. This will spawn your
local editor (as specified on the rshell commandline) and upload the modified file to the badge once you exit.

You can also use '*repl*' to enter the Micropython interpreter directly. print() statements and debug messages will be shown
here. If you are pasting code use 'ctrl-e' before you paste and 'ctrl-d' once your done (repl is weird man). Lastly,
you can use 'ctrl-x' to quit back to rshell. 

## INSTALLATION: The Plugin 'System'

To make it easier to interate code, I wanted my badge to always launch some hooks and handlers when it booted - irrespective
of the actual main Aiko application running. So here's a dodgy hack to load any .py files in a specific folder ('plugins')
on boot :)

You can apply this manually very easily:

* Edit main.py, and add this block of code just prior to the aiko.event.loop_thread() call:
~~~
# load_plugins(): Load all files from the 'plugins/' folder (instanced into $plugins["plugin_name"])
def load_plugins():
  import os
  plugins = dict()
  print("[Plugin] Searching for plugins...")
  for plugin_file in os.listdir('plugins'):                      # Find all files in the 'plugin' folder
    plugin_name = plugin_file[:-3]                                # Strip .py extension
    print("[Plugin] Loading Plugin '{}'\t(from path: 'plugins/{}')".format(plugin_name, plugin_file))
    try:
        plugins[plugin_name] = __import__("plugins/{}".format(plugin_name), globals(), locals(  ), [plugin_name])
    except ImportError as plugin_error:
        print("[Plugins] Error loading plugin '{}'\t{}".format(plugin_name, plugin_error), False)
        continue
# Plugin System - enable with plugins_enabled flag
if parameter("plugins_enabled"):
  load_plugins()

* mkdir 'plugins'

## INSTALLATION: Enabling the Handshake Plugin
* Copy '**handshake.py**' into the new 'plugins' folder

* Edit '**configuration/main.py**', add this to the 'settings' array:

  `"plugins_enabled":  True      # Autoload additional code from the 'plugins/' folder`
  ... remember to add a comma to the end of the previous element ('services_enabled')
