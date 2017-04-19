# Setup
## Hardware
* USB + Serial Backpack Kit with 16x2 RGB backlight positive on LCD-Black on RGB
  * www.adafruit.com/product/782
* 2 cheap(ish) USB hubs
* 6 cheap keyboards with at least one USB port
* 6 good(ish) quality USB cables
* 6 3D printed stands for screens
* Laptop with Linux
## How/What to Install
* CouchDB
* Ruby
* Run Bundle Install to Install ALL Ruby Dependencies
* User must have read access to event files (/dev/input)
  * On Ubuntu: can add user to input group
    * sudo usermod - aG input [username]
## Config YML
* Includes:
  * Scout Names
  * Scout Input
  * Scout Role
  * Scout’s size and shape on Master screen
## Script Setups
* Configtool
  * Run config tool
  * Have all scouts (except master) press number on screen and letter correlated to Scout number
  * Master presses Enter and Escape
* Pulling Matches
  * Call ruby lib/tba.rb [event code]
* Exporting Data
  * Call ruby lib/couchapi.rb [event code]
