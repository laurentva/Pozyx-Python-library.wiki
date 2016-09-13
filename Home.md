Welcome to the Pozyx-Python-library wiki! This requires Python 3. A Python 2 version will be made available separately.

### Prerequisites:
* Download and install Python 3, on Windows, make your life easier and make sure Python is in your PATH. A recommended install is therefore the [Anaconda Suite](https://www.continuum.io/downloads) by Continuum.
* Install the PySerial package. If you have pip installed, you can do this by writing `pip install pyserial` in your command line interface (cmd on Windows).
* **Windows only** install [ST's virtual COM driver](http://www.st.com/content/st_com/en/products/development-tools/software-development-tools/stm32-software-development-tools/stm32-utilities/stsw-stm32102.html)

### Installing this package.
As it's not yet available on PyPi, you will have to install the library from source. This is, however, very easy.
* Download the library as a zip file, or clone it in a folder.
* After changing your command window's working directory to the extracted/cloned folder, perform `python setup.py install`

Ta-da! PyPozyx is now installed.

 
### Is it really?
Yes! It definitely should be. Not convinced? If you followed all the steps correctly, and know which port your Pozyx is on, the following code should work:

    from pypozyx import *
    port = 'COMX' # on UNIX systems this will be '/dev/ttyACMX'
    p = PozyxSerial(port)
If your port is correct and the serial connection to the Pozyx isn't used by other software, this will run without any errors.

#### But! How do I know what port my Pozyx is on?
You can use existing software to directly monitor and interface with the Pozyx serially, but then again, why did you install this library? You can see the COM ports on your system easily using Python with:
`python -c "import serial.tools.list_ports;print(serial.tools.list_ports.comports()[0])"`
The ``[0]`` index lists the first detected COM port. If you have multiple serial devices attached, such as Arduino, you can use a higher index until you find the "Pozyx Virtual ComPort in FS Mode" descriptor.
 
