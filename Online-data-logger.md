**Tool OnlineLogger.exe**

Program intended to download current measurements (every 1 minute) from AZ 7798 datalogger to Google spreadsheet.

**Releases [here](https://github.com/merlokk/CO2Meter/releases/)**

**Last release (17.06.2015) [here](https://github.com/merlokk/CO2Meter/releases/tag/Release)**

The program need to have Google client ID and Google client secret. It can be obtained from [Google developers console](https://console.developers.google.com/project)

It needs to create a new project with rights to:
* Drive API		
* Google Cloud Storage
* Google Cloud Storage JSON API 

And then create **Client ID for native application**

And then copy **CLIENT ID** and **CLIENT SECRET**

Do not forget to fill the field **PRODUCT NAME** into **APIs & auth/consent screen** 	

After this you need to fill **COM port** number, **Google client ID** and **Google client secret** and click **save config**

Then **reload** server and check **auto save** check box.

Then look into your google drive into the **CO2Logger** folder. If you can see spreadsheet file - all is ok)