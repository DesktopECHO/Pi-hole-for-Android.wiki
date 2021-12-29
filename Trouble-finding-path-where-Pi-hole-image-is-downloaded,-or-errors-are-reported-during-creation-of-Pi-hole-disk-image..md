If you want to be sure about the file path location, download [InShot File Manager](https://play.google.com/store/apps/details?id=files.fileexplorer.filemanager) from the Play Store.  

Open it and browse to **p4a1x.tar.gz**, touch **...More** then **Properties** Here you will see the absolute path to the image download. 

Click **Copy Path** and paste that directly into Linux Deploy -- This way you can be 100% sure the location is correct.

If Linux Deploy shows errors about not being able to write to the Android filesystem, use the file manager to verify the image install location.  It's possible the folder you selected is not writable by Linux Deploy, and you need to pick a new location where Linux Deploy has read/write access.