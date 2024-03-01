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

sudo systemctl enable analog_reflector.service
sudo systemctl start analog_reflector.service
```