We welcome contributions to PLACE! 

If you would like to contribute an instrument driver, please use the standard format (as in the example below), which we are working to update all of our drivers to.  That way, everything will communicate together seamlessly in a master script.

    '''
    This is the doc string.  Here, include helpful info about using the driver, including examples.
    
    The following demonstrates a mock driver that uses serial RS-232 communication.

    @author: John Smith
    Date: January 1, 0000
    '''

    # import required packages for this driver only
    import serial


    class MyInstrument:
        '''
        Name the class of the instrument something logical, that relates to the functionality of the instrument, e.g. Spectrometer, MicrometerStage, etc.
        '''
        def __init__(self, port, baud):
            '''
            Define settings of the instrument, such as baudrate, USB port, IP address, etc. that can be defined by port, baud, etc... Examples are given below for a device that uses RS-232.
            '''
            self.ser = serial.Serial(
                port = port,
                baudrate = baud,
                parity = serial.PARITY_NONE,
                stopbits = serial.STOPBITS_ONE,
                bytesize = serial.EIGHTBITS
                )

        def openConnection(self):
            '''
            Here, include the code to connect to the instrument. 
            '''
            self.ser.close()
            self.ser.open()
            device_open = self.ser.isOpen()
            if device_open == True:
                self.ser.write('ExampleCommandToGetDeviceInfo\n')
                print 'connected to', self.ser.readline()
            else:
                print 'ERROR: unable to connect to Device'
                exit()
        

        def closeConnection(self):
            '''
            Code to close connection to device
            '''
            self.ser.close()
            print ('Connection to Device closed')
    
        def getSomething(self):
            '''
            When you would like to ask a device to return information, use the 'get' prefix followed by a descriptive term for what you are interested in, e.g. getBaud would logically return the baudrate of the device
            '''
            self.ser.write('ExampleCommandToGetInfo\n')
            return self.ser.readline()

        def setSomething(self,arg1):
            '''
            To change a setting on a device, use functions with the prefix 'set' followed by a descriptive term for the setting, e.g. setBaud would logically set the baudrate of the device.
            It is a good idea to incorporate a "check" statement to ensure the setting has been changed.
            '''
            self.ser.write('ExampleCommandToChangeSettingToArg1%s\n'%arg1)
            check = self.getSomething()
            if check == arg1:
                print 'Setting changed to %s'%arg1
            else:
                print 'ERROR: unable to change setting to %s'%arg1
 

Each device is allocated a folder, which should contain the driver, an `__init__.py` file, and any supplementary files, libraries, etc.  Be sure that none of these files are in violation of copyrights. A simple example to follow is the Polytec Vibrometer driver, which is located [here](https://github.com/PALab/PLACE/tree/master/place/automate/polytec):

A new instrument driver `MyDriver.py` (above) can be placed in a unique folder within the `PLACE/place/automate/` folder:

    PLACE/
        place/
            automate/    
                new_device/
                    MyDriver.py
                    __init__.py
   

Once installed, the module can be used in any script as follows:

    from place.automate.new_device.MyDriver import MyInstrument
    
    MS = MyInstrument()
    MS.openConnection() # open connection
    MS.setSomething(22) # set a parameter

Example scripts that use several of the drivers are located in the 'PLACE/bin' directory. 