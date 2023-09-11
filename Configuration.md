You can either Edit this configuration manually by editing the ***config.json*** file, or you can change those settings in the Program itself by clicking "Settings" in the bottom right: <br>
You can hover over any of the options to get a brief explanation on what that option does. <br>
![image](https://user-images.githubusercontent.com/43730681/232797308-5d2b38e4-dd00-4366-bd7b-e5fb3374edc0.png)

You can edit Word replacements by clicking the "Edit Word Replacements" button:

![image](https://user-images.githubusercontent.com/43730681/235309167-190135e9-024e-4bc2-a673-ce92db5e7833.png)

You can edit the emote settings by clicking the "Edit Emotes" button:

![image](https://user-images.githubusercontent.com/43730681/232797590-fbc99083-6c4d-4c46-8c10-89de5679ca10.png)

# Modifying SteamVR binding
You can set the boolean "sttlisten" in the Binding UI of SteamVR. Anyone who has set up OpenVR-Advanced-Settings might be familiar with that.
You can set it to any action that supports a boolean input. By default it is the left A button (X button on Oculus/Meta respectively).
![image](https://user-images.githubusercontent.com/43730681/210201138-d60d0936-22e5-4845-bbc1-4d1b0c412c43.png)

If you want to use a Chord, you have to create **empty actions** for the buttons you want to use for that chord and they will show up in the chrod menu: <br>
![image](https://user-images.githubusercontent.com/43730681/227457598-47b68d7b-3f4c-49d3-aa50-97c2b2bfeca7.png)
![image](https://user-images.githubusercontent.com/43730681/227457640-b2c3a55b-edad-4d66-84d7-5f331fe67ca4.png)

# Automatic launch with SteamVR
On first launch of the program, it registers as an Overlay app on SteamVR just like other well known programs like XSOverlay or OVRAdvancedSettings and can be launched on startup: <br>
![Screenshot 2022-12-04 184629](https://user-images.githubusercontent.com/43730681/205506892-0927ed45-69c6-480f-b4b3-bc02d89c151e.png) <br>
![Screenshot 2023-01-02 084823](https://user-images.githubusercontent.com/43730681/210209107-746196dd-7e19-47c4-a668-221824d44a4e.png)

After setting the option to ON it will launch the program on SteamVR startup.
If it doesnt show up, manually register the ´app.vrmanifest´ file by double clicking it and running it with SteamVR.