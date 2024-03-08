# Configuration

Step by step configuration of how to setup initial setup of a controller using WBM and SSH client.

### Prepare controller for Docker installation

1. Obtain IP address of a controller by either:
    * Connecting using USB-C cable (fixed IP: 192.168.42.42)
    * Temporary resetting IP address using reset button (refer to manual)
    * Setting up IP address using WAGO Ethernet Settings (refer to manual) and connecting using ethernet cable

2. Type IP address into web browser with trailing '/wbm' (example: 'https://192.168.0.1/wbm')
3. Log in using:
    * **login: admin**
    * **password: wago**
    > Please note, if controller has been used before, your login details may differ.
4. Navigate to **Configuration / Networking / Routing** and enable _IP Forwarding through multiple interfaces_
![image](https://github.com/WAGO-UK/cc100-flows/assets/131300470/15371059-1a91-4899-8842-21306560c891)

5. Attach an SD card (PLC has to be switched off!) and navigate to **Configuration / Mass Storage** to format the card.<br>
Select Filesystem type: _Ext4_ and choose a name the card directory.
![image](https://github.com/WAGO-UK/cc100-flows/assets/131300470/141802f6-903e-412f-a9e7-25fa90b31b0b)

6. Enable Docker from **Configuration / Docker**<br>
![image](https://github.com/WAGO-UK/cc100-flows/assets/131300470/8eb011b5-1734-4c74-a9f2-5974e16d2d39)

That concludes setup using Web-based Management page.
