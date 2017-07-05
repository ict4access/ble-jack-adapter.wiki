# DIY Bluetooth Switch Adapter wiki!

This is step by step guide for building your own, low cost, jack switches to Bluetooth adapter for iOS (Switch Control) or Android (Switch Access) BLE Adapter.

## The hardware
***
* Adafruit Feather 32u4 Bluefruit LE [board](https://learn.adafruit.com/adafruit-feather-32u4-bluefruit-le/overview).
* 4 Jack female 3.5mm Plugs (example is for 4, you can use more)
* 8 Dupont Wires female to male (2 wires for Jack plug)
* 1 micro USB to USB cable (For uploading the code/)
* 1 battery (example is Lipo battery 3.7V, but you can connect to AC/DC converter to 5V or use a bunch of AA/AAA batteries)
* If battery is present, you will need a lever switch.
* 1 box (not necessary but useful)

You may want to check [Feather assembly](https://learn.adafruit.com/adafruit-feather-32u4-bluefruit-le/assembly)

## The connections
***
Check image for pin connections:
[[https://github.com/ict4access/ble-jack-adapter/blob/master/bleAdapter.png|alt=Adafruit BLE with 4 jack inputs]]

## The programming
***
* Download & Install [Arduino IDE] (https://www.arduino.cc/en/Main/Software)
* Connect the board to a USB computer port (use USB to micro USB cable)
* On Arduino IDE select proper Board (e.g. Tools -> Board -> Adafruit Feather) and proper Port (e.g. COMXX Adafruit Feather).
  If you can't find the board name on list please check [Feather Arduino IDE Setup](https://learn.adafruit.com/adafruit-feather-32u4-bluefruit-le/setup).	
* Load the project to Arduino IDE and upload to the board.
* Pair the Adafruit keyboard to mobile devices (supporting Bluetoth Low Energy).
* Enjoy

In order to test adapter please connect a jack switch and create a new sw button for iOS Switch Control or Android Switch Access and test.

Example sends "A","B","C" and "D" keystrokes to mobile decives.
