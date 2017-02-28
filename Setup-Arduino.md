# Setup Arduino

## Add SparkFun Boards
Locate the 'Arduino Addon Files (IDE 1.5+)' Link on the Sparkfun Product Page for the Pro Micro 5V/16MHz (https://www.sparkfun.com/products/12640). In the 'Installation Instruction' section you will find this URL: https://raw.githubusercontent.com/sparkfun/Arduino_Boards/master/IDE_Board_Manager/package_sparkfun_index.json paste this in your Arduino Preferences 'Additional Boards Manager URLs' input field. Under 'Tools' > 'Board' > 'Boards Manager...' type 'sparkfun' and click on the 'Install' button. Select the 'SparkFun' > 'Pro Micro' board under 'Tools' > 'Board', then select 'ATmega32U4(5V, 16MHz)' under 'Tools' > ' Processor'.

**Note: ** You will find a detailed instructions under: https://learn.sparkfun.com/tutorials/pro-micro--fio-v3-hookup-guide

## Add RC522 RFID Library
Navigate to 'Sketch' > 'Include Library' > 'Manage Library'. Then search for 'MFRC522', select it and then click on the 'Install' button. After the installation was completed click on 'Close'.

## Add NeoPixel Library
Navigate to 'Sketch' > 'Include Library' > 'Manage Library'. Then search for 'NeoPixel', select 'Adafruit NeoPixel' and then click on the 'Install' button. After the installation was completed click on 'Close'.

## Add 'HID-Project' Library
The latest version of 'Klonk' firmware requires the 'HID-Project' Library. Download the Library form https://github.com/NicoHood/HID (on Github-Page click on 'Clone or download' -> 'Download ZIP') and install it into your Arduino IDE by navigating to 'Sketch' -> 'Include Library' -> 'Add .ZIP Library...').

## Add 'FasCRC' Library
In addition the latest version of 'Klonk' firmware requires the 'FastCRC' Library. Download the Library form https://github.com/FrankBoesing/FastCRC (on Github-Page click on 'Clone or download' -> 'Download ZIP') and install it into your Arduino IDE by navigating to 'Sketch' -> 'Include Library' -> 'Add .ZIP Library...').