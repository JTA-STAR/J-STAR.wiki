New version guide in Discord: https://discord.gg/JySeg9BgaN

First, enable Allstarlink DVSWitch Analog_reflector

Just support J‐STAR for RPi4B 3B , not support RPi 5B, BPiM2, RPi 2W

```
sudo systemctl enable asl-asterisk.service
sudo systemctl restart asl-asterisk.service
tail -100f /var/log/asterisk/messages

systemctl enable update-node-list.service  
systemctl start update-node-list.service 

sudo systemctl enable analog_bridge.service 
sudo systemctl start analog_bridge.service 

sudo systemctl enable mmdvm_bridge.service 
sudo systemctl start mmdvm_bridge.service
```

The following steps for reference.

### Part 1 , Allstarlink settings in J-STAR:

![J-Star-Alllink-1-iax](https://github.com/JTA-STAR/J-STAR/assets/22002824/7e63f610-1efa-4e45-9c3e-edf1430f3383)


![J-Star-Alllink-2-rpt](https://github.com/JTA-STAR/J-STAR/assets/22002824/0bfc2fbb-fd72-4bb5-a934-5410b2880171)


![J-Star-Alllink-3-extensions](https://github.com/JTA-STAR/J-STAR/assets/22002824/c55b4e18-bba5-4fb5-ac3e-cfb74c1b6341)


![J-Star-Alllink-4-suppermon ini](https://github.com/JTA-STAR/J-STAR/assets/22002824/9ebc9453-eef7-48e8-a002-eb69eb112f03)


![J-Star-Alllink-5-visit-link](https://github.com/JTA-STAR/J-STAR/assets/22002824/3d0d19ae-9d3b-4eb2-8b3a-9a474fcbfda7)

### Login your Allstarlink node and test:

![J-Star-Alllink-6-suppermon-dashboard](https://github.com/JTA-STAR/J-STAR/assets/22002824/49f82a26-c374-4186-9457-9963d3136097)


Use DVSwitch Mobile for_android QSO with Allstarlink public node

https://www.bi7jta.org/files/MMDVM_APP/DVSwitch%20Mobile_2.0.2_%E9%85%8D%E5%90%88BI7JTA3%E5%90%881-Pi-Star.apk
 
Use LinPhone or sip phone QSO with Allstarlink public node, and test.

https://www.bi7jta.org/files/MMDVM_APP/LinPhone%20for%20macOS%20%EF%BC%8CIOS%EF%BC%8CWindows.txt

### Part 2,FM Network , MMDVM

Enable your MMDVM repeater FM and FM Network 460800bps firmware, the Allstarlink private node: 1999

After do this , you can QSO with Allstarlink public node use FM radio,

![J-Star-Alllink-7-FM-FM-Network](https://github.com/JTA-STAR/J-STAR/assets/22002824/946a7c53-f942-4053-8e09-d2c7eca951ee)


### Part 3, DVSwitch
DVSwitch settings the Allstarlink private node: 1998

This will TX ,RX your MMDVM repeater FM Network QSO to BM/FreeDMR/XLX server

![J-Star-Alllink-8-Analog_Bridge_ini](https://github.com/JTA-STAR/J-STAR/assets/22002824/ccd1ff02-9831-41df-b206-32304cd9ae0b)


![J-Star-Alllink-9-MMDVM_Bridge_ini](https://github.com/JTA-STAR/J-STAR/assets/22002824/51654c4b-42c2-4321-88be-3722f591bf75)


![J-Star-Alllink-9-MMDVM_Bridge_ini2](https://github.com/JTA-STAR/J-STAR/assets/22002824/b3f2838e-6d2d-481c-90d4-3093f6d8256e)

### Part 4, Analog_reflector
Todo