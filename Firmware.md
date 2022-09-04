# Info

The project uses Espruino images build by Fanoush. Please check this page from time to time for new firmware image. 

> **9/9/2022** ->NEW 2.15 image, please **upgrade**
>
> **7/1/2022** ->NEW 2.12 image offers inmotion v12 support, please **upgrade**
> 
> [**Step4 P8 file**](https://github.com/enaon/eucWatch/raw/main/tools/hackme/step4-espruino_2v14_eucWatch_P8.zip)   or   [**Step4 P22/Pinetime file**](https://github.com/enaon/eucWatch/raw/main/tools/hackme/step4-espruino_2v14_eucWatch_P22.zipp)


# Espruino image Upgrade

1. Scan for the watch using daflasher, select it.
2. Press the "Start Bootloader" button. The button will turn gray.
3. Go back/exit daflasher.
4. Scan for the watch using daflasher, select the dfutarg device, this is the watch now.
5. Select "do dfu update".
6. Check the "use nordic" and uncheck the "toggle Bluetooth".
7. Press select, choose the latest step4 espruino image you downloaded from this site.

after upload is finished, the watch will restart and run the scripts, done.


> ** NOTICE: If the screen remains black after the upload is finished, please go to the loader and do an "install all apps" from the installer tab. 

