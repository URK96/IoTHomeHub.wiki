## IoT Module Configuration
본 Project는 Demo에 사용할 IoT Module을 예시로 제작하였습니다. 총 4개의 Module이 제작되었으며 종류는 다음과 같습니다.

* 온/습도
* 미세먼지
* 광센서
* 가스 감지

해당 Module들은 각각의 Code 파일로 구성되어 있으며, 각 Code File들은 Project 내에서 사용되는 Bluetooth Communication 규격이 정의된 헤더 파일을 포함합니다.   
또한 Bluetooth Serial Communication은 Arduino Nano & Uno의 한계로 H/W Serial Port 대신 기본 라이브러리로 제공되는 SoftwareSerial을 이용한 S/W Serial Port를 사용합니다.

### Before Work
Bluetooth Communication과 관련된 헤더 파일을 정상적으로 인식하기 위해 Arduino IDE가 기본적으로 참조하는 라이브러리 경로로 해당 Repository의 BTCommunication폴더를 복사하는 것을 권장합니다.

### 1. 온/습도 (HTSensor.ino)
온/습도 Module은 온/습도 센서인 DHT-22를 이용하여 온도 & 습도를 측정합니다. 추가로 일정 온도 이상이 되면 같이 장착된 Fan이 작동하는 부가 기능을 가지고 있습니다.   
DHT-22 센서는 추가 라이브러리를 필요로 합니다. Arduino IDE의 라이브러리 관리 항목에서 DHT 관련 라이브러리를 다운 받으신 후 빌드하시면 됩니다.   
[DHT-22 Datasheet](https://pdf1.alldatasheet.com/datasheet-pdf/view/1132459/ETC2/DHT22.html)

### 2. 미세먼지 (DustSensor.ino)
미세먼지 Module은 미세먼지 센서인 GP2Y1014AU를 이용하여 공기 중 미세먼지를 측정합니다. 추가로 일정 기준치 이상의 미세먼지가 검출되면 같이 장착된 Fan이 작동하는 부가 기능을 가지고 있습니다. 
GP2Y1014AU는 추가 라이브러리 없이 센서에서 측정된 값을 기준으로 결과를 얻을 수 있습니다. 자세한 내용은 관련 Datasheet를 참조하세요.   
[GP2Y1014AU Datasheet](https://global.sharp/products/device/lineup/data/pdf/datasheet/gp2y1010au_e.pdf)   

GP2Y1014AU 이외에도 다른 미세먼지 센서를 사용할 수 있습니다. 이 경우 Source Code에서 미세먼지를 측정하는 부분을 수정해야 합니다.

### 3. 광센서 (CDSSensor.ino)
광센서 Module은 일반적인 CDS 센서를 이용하여 광량을 측정합니다. 추가로 일정 기준치 이하의 광량이 측정되면 같이 장착된 LED가 켜지게 됩니다.   
해당 Module은 별도의 추가 라이브러리가 필요하지 않습니다.

### 4. 가스감지 (CO2GasSensor.ino)
가스감지 Module은 가스센서인 MQ135를 이용하여 가스를 검출합니다. 센서가 측정할 수 있는 가스 종류는 여러 개 있지만 본 Project에서는 CO2에 대한 검출 값만 사용합니다. 추가로 일정 범위의 가스 농도마다 같이 장착된 3개의 LED가 차례로 점등됩니다.   
MQ135는 추가 라이브러리가 필요합니다. Arduino IDE의 라이브러리 관리 항목에서 MQUnifiedsensor 라이브러리를 다운 받으신 후 빌드하시면 됩니다.   
[MQ135 Datasheet](http://www.datasheet.kr/ic/605077/MQ135-datasheet-pdf.html)