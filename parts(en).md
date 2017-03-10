This page is a list of parts which is checked to connect to GPIO and I2C port of CHIRIMEN. Please let us know the condition of your parts.

- `Parts` puts your pats name and URL. You do not need to inform us parts if it is ordinary.


- Please puts URL like below for `Schematic` and `Example`. We are correcting both information that `how did you connected to schematic it` and `how you wrote code` because there are many cases unworked just only directly connected to a device.

_`[Schematic](URL)`_
_`[Example](URL)`_


# Parts list. Directly connected to GPIO port of CHIRIMEN with web GPIO API

|Parts Name|Schematic|Example|Firmware|Comment|
|:---|:---|:----------|:---|:---|
|LED |[Schematic](https://github.com/naokisekiguchi/WoTsignageText/blob/master/images/ledBlinkBreadboard.png)|[example](https://github.com/chirimen-oh/examples/tree/master/LEDblink)|[CMN2015-1_B2GOS-20160808](https://github.com/chirimen-oh/release/releases/tag/CMN2015-1_B2GOS-20160808)|It's worked. LED which 3mm or 5mm shell type and whether surface-mounting type or not is connected when Anode connects to GPIO, Cathode connects to GND, puts resistance(200Ω-1kΩ) between Anode and GPIO. But it will light before the application starts. So I recommend to connect Pulldown port initially.|
|Tactical switches of Momentary type |[Schematic](https://github.com/naokisekiguchi/WoTsignageText/blob/master/images/tactSwitchBreadboard.png)|[example](https://github.com/chirimen-oh/examples/tree/master/button)|[CMN2015-1_B2GOS-20160808](https://github.com/chirimen-oh/release/releases/tag/CMN2015-1_B2GOS-20160808)|It's worked. Any tact switches of Momentary type are successfully connected. It's required to connect Pullup port if you want to do same as sample.|
|[TA7291P (Motor Driver)](http://akizukidenshi.com/catalog/g/gI-02001/)|[Schematic](http://chrmn.dfm.lrv.jp/assets/TA7291P-schematic.png)|[example](https://github.com/tadfmac/chirimen-expr/tree/master/expr/gpio-ta7291p)|[CMN2015-1_B2GOS-20170301](https://github.com/chirimen-oh/release/releases/tag/CMN2015-1_B2GOS-20170301)|It's worked with [controller](http://mz4u.net/chirimen/remocon/)|


# Parts lists. Directly connected to CHIRIMEN with web I2C API


|Parts Name|Schematic|Example|Firmware|Comment|
|:---|:---|:----------|:---|:---|
|[MCP4018](http://akizukidenshi.com/catalog/g/gI-07610/)|[Schematic](http://chrmn.dfm.lrv.jp/assets/mcp4018-schematic.png)|[example](http://qiita.com/tadfmac/items/04257bfe982ba0f050bb)|[CMN2015-1_B2GOS-20160808](https://github.com/chirimen-oh/release/releases/tag/CMN2015-1_B2GOS-20160808)|Confirmed only write. Confirmed to continue 5 hours to write between 30ms interval.|
|[PAJ7620(Grove Gesture V1.0)](http://wiki.seeed.cc/Grove-Gesture_v1.0/)|[Schematic](http://chrmn.dfm.lrv.jp/assets/paj7620-schematic.png)|[example](https://github.com/chirimen-oh/examples/tree/master/i2c-PAJ7620-Gesture)|[CMN2015-1_B2GOS-20160808](https://github.com/chirimen-oh/release/releases/tag/CMN2015-1_B2GOS-20160808)|Only enabled basic gesture. And confirmed how I expected. connected to VDD 3.3v.|
|[Grove I2C OLED Display](https://www.seeedstudio.com/grove-oled-display-12864-p-781.html)|[Schematic](http://chrmn.dfm.lrv.jp/assets/oledDisplay.png)|[example](https://github.com/tadfmac/examples/tree/oled_display/i2c-PAJ7620-Gesture)|[CMN2015-1_B2GOS-20160808](https://github.com/chirimen-oh/release/releases/tag/CMN2015-1_B2GOS-20160808)|Very low performance. It costs approximately 15s for write 8 and approximately 10s for write 10 by my writing character sample. Connected to VDD 3.3.|
|[SRF02 (Ultrasonic sensor)](http://akizukidenshi.com/catalog/g/gM-06685/)|[Schematic](https://github.com/naokisekiguchi/WoTsignageText/blob/master/images/srf02Breadboard.jpg)|[example](https://github.com/chirimen-oh/examples/tree/master/i2c-SRF02)|[CMN2015-1_B2GOS-20160808](https://github.com/chirimen-oh/release/releases/tag/CMN2015-1_B2GOS-20160808)|It's worked. Connected to VDD 5v.|
|[ADT7410 (Temperature sensor)](http://akizukidenshi.com/catalog/g/gM-06675/)|[Schematic](https://github.com/naokisekiguchi/WoTsignageText/blob/master/images/adt7410Breadboard.jpg)|[example](https://github.com/chirimen-oh/examples/tree/master/i2c-ADT7410)|[CMN2015-1_B2GOS-20160808](https://github.com/chirimen-oh/release/releases/tag/CMN2015-1_B2GOS-20160808)|It's worked. But the sensor is later catching up with temperature when connected to VDD 3.3v. I suppose to be specification of ADT7410.|
|[S11059-02DT (Digital Color Sensor)](http://akizukidenshi.com/catalog/g/gK-08316/)|[Schematic](http://chrmn.dfm.lrv.jp/assets/s11059-schematic.png)|[example](https://github.com/chirimen-oh/examples/tree/master/i2c-S11059)|[CMN2015-1_B2GOS-20160808](https://github.com/chirimen-oh/release/releases/tag/CMN2015-1_B2GOS-20160808)|It's worked. Connected to VDD 3.3v.|
|[Grove I2C Digital light sensor](https://www.switch-science.com/catalog/1174/)|[Schematic](https://github.com/naokisekiguchi/WoTsignageText/blob/master/images/groveLightBreadboard.png)|[example](https://github.com/chirimen-oh/examples/tree/master/i2c-grove-light)|[CMN2015-1_B2GOS-20160808](https://github.com/chirimen-oh/release/releases/tag/CMN2015-1_B2GOS-20160808)|It's worked. Connected to VDD 3.3v.|
|[PCA9685 (PWM/Servo Deriver)](https://www.switch-science.com/catalog/961/)|[Schematic](https://github.com/naokisekiguchi/WoTsignageText/blob/master/chirimenServo.md)|[example](https://github.com/chirimen-oh/examples/tree/master/i2c-PCA9685)|[CMN2015-1_B2GOS-20160808](https://github.com/chirimen-oh/release/releases/tag/CMN2015-1_B2GOS-20160808)|It's worked when connected to [SG90 (Servomotor)](http://akizukidenshi.com/catalog/g/gM-08761/) and to VDD 5v. Note: You also need to supply 5v V "terminal".|
|[Grove I2C three-axis acceleration sensor, powered by ADXL345](https://www.switch-science.com/catalog/972/)|[Schematic](https://github.com/chirimen-oh/CHIRIMEN-tools/blob/master/Fritzing/SampleSketch_breadboard.jpg)|[example](https://github.com/chirimen-oh/examples/tree/master/i2c-grove-accelerometer)|[CMN2015-1_B2GOS-20160808](https://github.com/chirimen-oh/release/releases/tag/CMN2015-1_B2GOS-20160808)|It's worked. Connected to VDD 3.3v.|
|[Adafruit ADS2015 4ch ADC](https://www.adafruit.com/products/1083)|[Schematic](https://gist.github.com/tadfmac/aa66441a66506c6c2063c3094686dcaf)|[example](https://github.com/tadfmac/chirimen-expr/tree/master/expr/i2ctest-ADS1015)|[CMN2015-1_B2GOS-20170120](https://github.com/chirimen-oh/release/releases/tag/CMN2015-1_B2GOS-20170120)|It's worked. Connected to VDD 3.3v.|
|[Adafruit8x8 1.2" Bi-Color LED Backpack](https://learn.adafruit.com/adafruit-led-backpack/downloads#8x8-1-dot-2-bi-color-led-backpack)|[Schematic](https://github.com/masahirokakishita/Chirimen/blob/master/HT16K33/8x8BiColorLEC.png)|[example](https://github.com/masahirokakishita/Chirimen/tree/master/HT16K33)|[CMN2015-1_B2GOS-20170120](https://github.com/chirimen-oh/release/releases/tag/CMN2015-1_B2GOS-20170120)|It's worked. Connected to VDD 3.3v.|

# Parts lists.　Connect CHIRIMEN via PWM, ADC driver or etc.


|Parts Name|Schematic|Example|Firmware|Comment|
|:---|:---|:----------|:---|:---|
|[SG90 (Servomotor)](http://akizukidenshi.com/catalog/g/gM-08761/)|[Schematic](https://github.com/naokisekiguchi/WoTsignageText/blob/master/chirimenServo.md)|[example](https://github.com/chirimen-oh/examples/tree/master/i2c-PCA9685)|[CMN2015-1_B2GOS-20160808](https://github.com/chirimen-oh/release/releases/tag/CMN2015-1_B2GOS-20160808)|It's worked when [PCA9685 (PWM/Servo driver)](https://www.switch-science.com/catalog/961/) connected to I2C.|
|Potentiometer|[Schematic](https://gist.github.com/tadfmac/aa66441a66506c6c2063c3094686dcaf)|[example](https://github.com/tadfmac/chirimen-expr/tree/master/expr/i2ctest-ADS1015)|[CMN2015-1_B2GOS-20170120](https://github.com/chirimen-oh/release/releases/tag/CMN2015-1_B2GOS-20170120)|It's worked via ADS2015 (ADC) connected to I2C.|
|Photo Register(CdS Cell [For example](http://akizukidenshi.com/catalog/g/gI-00110/))|[Schematic](https://gist.github.com/tadfmac/aa66441a66506c6c2063c3094686dcaf)|[example](https://github.com/tadfmac/chirimen-expr/tree/master/expr/i2ctest-ADS1015)|[CMN2015-1_B2GOS-20170120](https://github.com/chirimen-oh/release/releases/tag/CMN2015-1_B2GOS-20170120)|It's worked via ADS2015 (ADC) connected to I2C.|
|[Grove Moisture Sensor](http://wiki.seeed.cc/Grove-Moisture_Sensor/)|[Schematic](https://gist.github.com/tadfmac/aa66441a66506c6c2063c3094686dcaf)|[example](https://github.com/tadfmac/chirimen-expr/tree/master/expr/i2ctest-ADS1015)|[CMN2015-1_B2GOS-20170120](https://github.com/chirimen-oh/release/releases/tag/CMN2015-1_B2GOS-20170120)|It's worked via ADS2015 (ADC) connected to I2C.|
|[Grove Sound Sensor](http://wiki.seeed.cc/Grove-Sound_Sensor/)|[Schematic](https://gist.github.com/tadfmac/aa66441a66506c6c2063c3094686dcaf)|[example](https://github.com/tadfmac/chirimen-expr/tree/master/expr/i2ctest-ADS1015)|[CMN2015-1_B2GOS-20170120](https://github.com/chirimen-oh/release/releases/tag/CMN2015-1_B2GOS-20170120)|It's worked via ADS2015 (ADC) connected to I2C.|

