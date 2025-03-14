Find BP_LSMActor and drag it to the level: 

![image](https://github.com/user-attachments/assets/73df9032-55e6-480b-9d46-b9cda18dde06)

![image](https://github.com/user-attachments/assets/2c6737e1-02f7-4e81-8a92-7588ebbdd197)

_**BP_LSMActor should be placed at the Persistent level, in sub-levels and LevelInstances have not been tested yet!**_

***

On the right side of the Details panel, you will see the settings for this Actor:

![image](https://github.com/user-attachments/assets/a33eac65-fa54-4725-8ef1-7fbf91c9468c)

![image](https://github.com/user-attachments/assets/99f435a2-a0fd-4115-828a-f1235e478425)

***

Specify the LevelInstances and Sublevers that you want this zone to load and unload:

![image](https://github.com/user-attachments/assets/12856e82-d6dc-4768-bafc-3619914fba2b)

***

Specify Detect and Lost radiuses:

![image](https://github.com/user-attachments/assets/7c3a09ae-0371-459d-9315-91b6bde97f81)

***

Specify Detect and Lost intervals, they are responsible for the frequency that automatically checks for the presence of an Actor with an LSMTrack component inside! 

![image](https://github.com/user-attachments/assets/dee868be-0d4b-46bd-8818-66dd72c4bd7d)

***

Enable or disable bStartLoaded. If off, by default these levels will be unloaded during BeginPlay, if on, the levels will be loaded during BeginPlay!

![image](https://github.com/user-attachments/assets/81178368-d4cd-4400-a1a6-21dbaa27c1e5)

***
