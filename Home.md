Welcome to the semaforo wiki!

Uses: Esp8266 (Lolin)

- D0 (GPIO16) connected to the yellow light by a relay
- D1 (GPIO5) connected to the green light by a relay
- D2 (GPIO4) connected to the red light by a relay

![Lolin Pinout](https://www.theengineeringprojects.com/wp-content/uploads/2018/10/Introduction-to-NodeMCU-V3.png)

Here is where you get a tutorial on how to do the Micropython firmware installation: 

https://docs.micropython.org/en/latest/esp8266/tutorial/intro.html

Download the firmware image from TinyWeb project library, in order to have a RESTful server. 
Last official Micropython images have some compatibility issues with TinyWeb library, so download the Tinyweb firmware images.

https://github.com/belyalov/tinyweb

How to write the firmware
```
esptool.py --port /dev/ttyUSB0 --baud 460800 write_flash --flash_size=detect 0 esp8266-20170108-v1.8.7.bin
```
Remember to erase flash before. USING THE LAST esptool, which I download using pipenv (but of course you have to have access to ttyUSB as user, since using 'sudo' will not carry the virtual env). A lot of failing attempts were due to esptool shipped with ubuntu...

I connect to the Micropython REPL by USB cable 
```picocom /dev/ttyUSB0 -b 115200```
and pressing Ctrl-C to enter REPL.

Usefull commands: 
- Crtl-a-x to exit
- Crtl-E to enter REPL paste mode
- Crtl-D to close paste mode.

## Connect the board

```python
def do_connect():
    import network
    sta_if = network.WLAN(network.STA_IF)
    if not sta_if.isconnected():
        print('connecting to network...')
        sta_if.active(True)
        sta_if.connect('SSID', 'password')
        while not sta_if.isconnected():
            pass
    print('network config:', sta_if.ifconfig())

do_connect()

```