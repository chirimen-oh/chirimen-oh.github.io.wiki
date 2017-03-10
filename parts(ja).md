CHIRIMENのGPIOポート、I2Cポートに接続確認したパーツの一覧です。    
みなさまの情報提供をお願いいたします。    

- 「パーツ名」欄には、パーツ名と、入手先のリンクを貼ってください。汎用的なパーツについては必須ではありません。     
- 「回路」「サンプルコード」欄には下記形式でURLを貼ってください。GPIOやI2Cにつなぐモノの多くはPartsです。繋げば動くというデバイスとは違うものが多く含まれますので、どのような回路でつないだのか？、その回路をもとに、どのようなコードで動かしたのか？がセットで情報収集できていないと意味がありません。    

"[回路](URL)"    
"[サンプルコード](URL)"    

# CHIRIMENのGPIOポートに直接接続（回路形成）しWeb GPIO API 経由で動作確認したパーツの一覧

|パーツ名|回路|サンプルコード|確認ファームウエア|備考(動作状況等)|
|:---|:---|:----------|:---|:---|
|LED |[回路](https://github.com/naokisekiguchi/WoTsignageText/blob/master/images/ledBlinkBreadboard.png)|[サンプルコード](https://github.com/chirimen-oh/examples/tree/master/LEDblink)|[CMN2015-1_B2GOS-20160808](https://github.com/chirimen-oh/release/releases/tag/CMN2015-1_B2GOS-20160808)|特に問題なく動作。LEDについては5mm砲弾型、3mm砲弾型、表面実装問わずGPIOポートに200Ω〜1KΩ程度の抵抗（LEDのカラーや種類により発光に適した抵抗値が異なる）を経由してアノードを接続、カソードをGNDに接続することで動作可能。アプリ起動前から微妙に光ってしまうので初期Pulldownポートに接続推奨|
|タクトスイッチ(モーメンタリ) |[回路](https://github.com/naokisekiguchi/WoTsignageText/blob/master/images/tactSwitchBreadboard.png)|[サンプルコード](https://github.com/chirimen-oh/examples/tree/master/button)|[CMN2015-1_B2GOS-20160808](https://github.com/chirimen-oh/release/releases/tag/CMN2015-1_B2GOS-20160808)|特に問題なく動作。モーメンタリタイプのタクトスイッチであれば、形状問わず接続、同様動作が可能。今回動作確認したサンプルと同じ動作を実施するためには、Pullupポートに接続する必要がある|
|[TA7291P (Motor Driver)](http://akizukidenshi.com/catalog/g/gI-02001/)|[回路](http://chrmn.dfm.lrv.jp/assets/TA7291P-schematic.png)|[サンプルコード](https://github.com/tadfmac/chirimen-expr/tree/master/expr/gpio-ta7291p)|[CMN2015-1_B2GOS-20170301](https://github.com/chirimen-oh/release/releases/tag/CMN2015-1_B2GOS-20170301)|特に問題なく動作。[リモコン](http://mz4u.net/chirimen/remocon/)から操作してください|

# CHIRIMENのI2Cポートに直接接続（回路形成）しWeb I2C API 経由で動作確認したパーツの一覧

|パーツ名|回路|サンプルコード|確認ファームウエア|備考(動作状況等)|
|:---|:---|:----------|:---|:---|
|[MCP4018](http://akizukidenshi.com/catalog/g/gI-07610/)|[回路](http://chrmn.dfm.lrv.jp/assets/mcp4018-schematic.png)|[サンプルコード](http://qiita.com/tadfmac/items/04257bfe982ba0f050bb)|[CMN2015-1_B2GOS-20160808](https://github.com/chirimen-oh/release/releases/tag/CMN2015-1_B2GOS-20160808)|writeのみ確認。30msインターバルでの書き込みも問題なく動作 (5時間連続動作を確認)|
|[PAJ7620(Grove Gesture V1.0)](http://wiki.seeed.cc/Grove-Gesture_v1.0/)|[回路](http://chrmn.dfm.lrv.jp/assets/paj7620-schematic.png)|[サンプルコード](https://github.com/chirimen-oh/examples/tree/master/i2c-PAJ7620-Gesture)|[CMN2015-1_B2GOS-20160808](https://github.com/chirimen-oh/release/releases/tag/CMN2015-1_B2GOS-20160808)|基本的なジェスチャー判定のみ実装。期待動作を確認 ※VDD 3.3V接続|
|[Grove I2C OLED Display](https://www.seeedstudio.com/grove-oled-display-12864-p-781.html)|[回路](http://chrmn.dfm.lrv.jp/assets/oledDisplay.png)|[サンプルコード](https://github.com/tadfmac/examples/tree/oled_display/i2c-PAJ7620-Gesture)|[CMN2015-1_B2GOS-20160808](https://github.com/chirimen-oh/release/releases/tag/CMN2015-1_B2GOS-20160808)|キャラクター書き込みサンプルを作成。1画面書き換えにwrite8()版で15秒程度、write16版でも10秒弱かかるため実用的なパフォーマンスは得られていない ※VDD 3.3V接続|
|[SRF02 (超音波センサー)](http://akizukidenshi.com/catalog/g/gM-06685/)|[回路](https://github.com/naokisekiguchi/WoTsignageText/blob/master/images/srf02Breadboard.jpg)|[サンプルコード](https://github.com/chirimen-oh/examples/tree/master/i2c-SRF02)|[CMN2015-1_B2GOS-20160808](https://github.com/chirimen-oh/release/releases/tag/CMN2015-1_B2GOS-20160808)|特に問題なく期待動作 ※VDD 5V接続|
|[ADT7410 (温度センサー)](http://akizukidenshi.com/catalog/g/gM-06675/)|[回路](https://github.com/naokisekiguchi/WoTsignageText/blob/master/images/adt7410Breadboard.jpg)|[サンプルコード](https://github.com/chirimen-oh/examples/tree/master/i2c-ADT7410)|[CMN2015-1_B2GOS-20160808](https://github.com/chirimen-oh/release/releases/tag/CMN2015-1_B2GOS-20160808)|特に問題なく期待動作(少し温度の変化への追従が遅いようだが、ADT7410側の仕様とおもわれる) ※VDD 3.3V接続|
|[S11059-02DT (デジタルカラーセンサー)](http://akizukidenshi.com/catalog/g/gK-08316/)|[回路](http://chrmn.dfm.lrv.jp/assets/s11059-schematic.png)|[サンプルコード](https://github.com/chirimen-oh/examples/tree/master/i2c-S11059)|[CMN2015-1_B2GOS-20160808](https://github.com/chirimen-oh/release/releases/tag/CMN2015-1_B2GOS-20160808)|特に問題なく期待動作 ※VDD 3.3V接続|
|[Grove I2C デジタル光センサー](https://www.switch-science.com/catalog/1174/)|[回路](https://github.com/naokisekiguchi/WoTsignageText/blob/master/images/groveLightBreadboard.png)|[サンプルコード](https://github.com/chirimen-oh/examples/tree/master/i2c-grove-light)|[CMN2015-1_B2GOS-20160808](https://github.com/chirimen-oh/release/releases/tag/CMN2015-1_B2GOS-20160808)|特に問題なく期待動作 ※VDD 3.3V接続|
|[PCA9685 (PWM/サーボ ドライバー)](https://www.switch-science.com/catalog/961/)|[回路](https://github.com/naokisekiguchi/WoTsignageText/blob/master/chirimenServo.md)|[サンプルコード](https://github.com/chirimen-oh/examples/tree/master/i2c-PCA9685)|[CMN2015-1_B2GOS-20160808](https://github.com/chirimen-oh/release/releases/tag/CMN2015-1_B2GOS-20160808)|[SG90 (サーボモーター)](http://akizukidenshi.com/catalog/g/gM-08761/)を接続して動作。特に問題なく期待動作 ※VDD 5V接続、V+端子にも5V供給が必要。詳細は回路URL参照|
|[Grove I2C 三軸加速度センサ ADXL345搭載](https://www.switch-science.com/catalog/972/)|[回路](https://github.com/chirimen-oh/CHIRIMEN-tools/blob/master/Fritzing/SampleSketch_breadboard.jpg)|[サンプルコード](https://github.com/chirimen-oh/examples/tree/master/i2c-grove-accelerometer)|[CMN2015-1_B2GOS-20160808](https://github.com/chirimen-oh/release/releases/tag/CMN2015-1_B2GOS-20160808)|[特に問題なく期待動作 ※VDD 3.3V接続|
|[Adafruit ADS2015 4ch ADC](https://www.adafruit.com/products/1083)|[回路](https://gist.github.com/tadfmac/aa66441a66506c6c2063c3094686dcaf)|[サンプルコード](https://github.com/tadfmac/chirimen-expr/tree/master/expr/i2ctest-ADS1015)|[CMN2015-1_B2GOS-20170120](https://github.com/chirimen-oh/release/releases/tag/CMN2015-1_B2GOS-20170120)|[特に問題なく期待動作 ※VDD 3.3V接続|
|[Adafruit8x8 1.2" Bi-Color LED Backpack](https://learn.adafruit.com/adafruit-led-backpack/downloads#8x8-1-dot-2-bi-color-led-backpack)|[回路](https://github.com/masahirokakishita/Chirimen/blob/master/HT16K33/8x8BiColorLEC.png)|[サンプルコード](https://github.com/masahirokakishita/Chirimen/tree/master/HT16K33)|[CMN2015-1_B2GOS-20170120](https://github.com/chirimen-oh/release/releases/tag/CMN2015-1_B2GOS-20170120)|[特に問題なく期待動作 ※VDD 3.3V接続|

# CHIRIMENにPWMやADCドライバ等を経由して接続し動作確認したパーツの一覧

|パーツ名|回路|サンプルコード|確認ファームウエア|備考(動作状況等)|
|:---|:---|:----------|:---|:---|
|[SG90 (サーボモーター)](http://akizukidenshi.com/catalog/g/gM-08761/)|[回路](https://github.com/naokisekiguchi/WoTsignageText/blob/master/chirimenServo.md)|[サンプルコード](https://github.com/chirimen-oh/examples/tree/master/i2c-PCA9685)|[CMN2015-1_B2GOS-20160808](https://github.com/chirimen-oh/release/releases/tag/CMN2015-1_B2GOS-20160808)|[I2Cポートに接続したPCA9685 (PWM/サーボ ドライバー)](https://www.switch-science.com/catalog/961/)経由で動作確認。特に問題なく期待動作|
|可変抵抗器（ポテンショメータ）|[回路](https://gist.github.com/tadfmac/aa66441a66506c6c2063c3094686dcaf)|[サンプルコード](https://github.com/tadfmac/chirimen-expr/tree/master/expr/i2ctest-ADS1015)|[CMN2015-1_B2GOS-20170120](https://github.com/chirimen-oh/release/releases/tag/CMN2015-1_B2GOS-20170120)|ADS2015 (ADC)経由で動作確認。特に問題なく動作|
|CdSセル（たとえば[コレ](http://akizukidenshi.com/catalog/g/gI-00110/)など）|[回路](https://gist.github.com/tadfmac/aa66441a66506c6c2063c3094686dcaf)|[サンプルコード](https://github.com/tadfmac/chirimen-expr/tree/master/expr/i2ctest-ADS1015)|[CMN2015-1_B2GOS-20170120](https://github.com/chirimen-oh/release/releases/tag/CMN2015-1_B2GOS-20170120)|ADS2015 (ADC)経由で動作確認。特に問題なく動作|
|[Grove 水分センサー](http://wiki.seeed.cc/Grove-Moisture_Sensor/)|[回路](https://gist.github.com/tadfmac/aa66441a66506c6c2063c3094686dcaf)|[サンプルコード](https://github.com/tadfmac/chirimen-expr/tree/master/expr/i2ctest-ADS1015)|[CMN2015-1_B2GOS-20170120](https://github.com/chirimen-oh/release/releases/tag/CMN2015-1_B2GOS-20170120)|ADS2015 (ADC)経由で動作確認。特に問題なく動作|
|[Grove サウンドセンサー](http://wiki.seeed.cc/Grove-Sound_Sensor/)|[回路](https://gist.github.com/tadfmac/aa66441a66506c6c2063c3094686dcaf)|[サンプルコード](https://github.com/tadfmac/chirimen-expr/tree/master/expr/i2ctest-ADS1015)|[CMN2015-1_B2GOS-20170120](https://github.com/chirimen-oh/release/releases/tag/CMN2015-1_B2GOS-20170120)|ADS2015 (ADC)経由で動作確認。特に問題なく動作|


