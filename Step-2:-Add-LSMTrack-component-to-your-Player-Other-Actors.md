LSMTrack Component - any Actor with this component will work as a trigger for LSMActor. For example, if PlayerCharacter with LSMTrack component enters the LSMActor zone, levels will be loaded, and when the player leaves the zone, levels will be automatically unloaded! You can also use it for your AIs, for example, so that a zone doesn't unload while there are live AIs in that zone. Or for example for the Airdrop, so that when it flies over a level that is unloaded, that it automatically loads and the Airdrop doesn't fall under the level!

***

For an example, open your Player Character Blueprint and add the LSMTrack component:

![image](https://github.com/user-attachments/assets/66cdfdf0-a90f-45d0-a876-133844593879)

![image](https://github.com/user-attachments/assets/9a1e8c9e-8962-447b-a541-79d08ac5a84d)

***

You can also add and destroy a component in the Runtime:

![image](https://github.com/user-attachments/assets/4478e6dd-54d3-4cd2-a5ea-ea1c0f0058d7)

***
