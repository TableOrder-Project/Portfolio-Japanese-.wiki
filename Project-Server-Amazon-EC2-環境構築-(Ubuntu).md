# RealTime MQTTを使用するため Amazon EC2 Server 構築
# 担当 : Ubuntuを利用したServer通信

- Instance Type : t3.micro

- OS : Ubuntu

- Spec : vCPU : 2개 , Memory : 1GB 

- Inbound Rules : HTTP(80) , SSH(22) , HTTPS(443)

-  Custom TCP(11884) - MQTT 通信用

- MQTT Server : Mosquitto 

![image](https://github.com/user-attachments/assets/846f6ef7-2022-4f2e-bc3e-9215d9731b7c)
