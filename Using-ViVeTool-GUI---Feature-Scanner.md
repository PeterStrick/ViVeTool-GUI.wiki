#### Using the ViVeTool GUI Feature Scanner is quite easy. Once you launch it you will be walked through setting up the pre-requirements. Just follow the on-screen prompts and press on Continue.

![image](https://user-images.githubusercontent.com/60312421/160907067-1e93c869-1b16-4a00-9de6-4b4b41812d08.png)

[Link to the Windows Debugging Tools](https://developer.microsoft.com/de-de/windows/downloads/windows-sdk/)

### It is also important to make sure that the following option is selected while installing the Windows SDK

![winsdksetup_IRDzlMIp0q](https://user-images.githubusercontent.com/60312421/160911048-560df439-5d10-411b-a429-4e4bbb0754cc.png)

---

#### Now the Feature Scanner will download Debug Symbols of Files in `C:\Windows`, `C:\Program Files`, and `C:\Program Files (x86)` 

#### This will take a long time, depending on how many applications are installed on the system.

![ViVeTool_GUI FeatureScanner_AKGUGr0cJf](https://user-images.githubusercontent.com/60312421/160909648-237bb0e4-6d57-4d82-bd8f-d0085800ddb4.png)

---

#### After the Symbol download is completed, the Feature Scanner will begin to scan all the .pdb files and write any Feature IDs and Names to a Feature List Text file.

#### This will take a bit, depending on how good your CPU and Hard Drive are.

![image](https://user-images.githubusercontent.com/60312421/162812375-6540a752-914d-4c25-97f3-ba3bbb455a10.png)

#### Note: You can see the currently scanned .pdb file by opening the minimized mach2 window.

---

#### After the scan is completed, you are presented with an option to either copy the Feature List to the Desktop, or to clear the Symbol Folder.

![ViVeTool_GUI FeatureScanner_RgmlKPZcPv](https://user-images.githubusercontent.com/60312421/162812779-7756949c-174e-4955-af6b-373b5dd1e833.png)

