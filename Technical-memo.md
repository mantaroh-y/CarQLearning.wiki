## ODB2
 - https://github.com/grimlockrocks/pi-bluetooth-obd
 - https://github.com/YangChuan80/KatyOBD
 - https://python-obd.readthedocs.io/en/latest/  (I don't like python...)
 - https://github.com/gilbitron/Cardash  (This can use in node.js environment)
 - https://github.com/EricSmekens/node-serial-obd

ELM327 自体、Serial port 接続として認識するので、obd-serial を使うのが一番早い。
car-app-backend も odb-serial を利用している。

## Backend server
 ### requirement
  - WiFi
  - Serial Port
  - Low energy(5V/1.2A以下)
  - High temparature environment.

## Deployment : Meteor
 - https://meteor-universal.tumblr.com/