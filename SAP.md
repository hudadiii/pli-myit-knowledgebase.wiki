# SAP: Unable to print 1 sided
**Issue:** Upon printing via SAP, user tries to print 4 pages, but it printed as 2 pages.

**myREQUEST Reference:** https://myrequest.pli-petronas.com/Analyst/Forms/Open/672ff0c5-1863-4bed-13b6-f5322ab3d3b8?viewId=92833356-c08c-30de-ff80-9e177edfc9be

**Resolution:** 
* Remote to user's device.
* Advise user to print.
* In the **SAP Printing Setting**, change the properties from **Flip Long Edge** to **1 Sided Print** for multiple times.
<img width="348" height="421" alt="image" src="https://github.com/user-attachments/assets/18320220-842b-4785-a63d-6fd3c1fe254d" />

* Click on **Register to Saved Settings** and name it as **1 Sided**.
<img width="648" height="804" alt="image" src="https://github.com/user-attachments/assets/aa581fc6-4049-445e-926c-f855838dcd80" />

* Advise user to **tick on the 1 sided** as in the starred.

**Note:** Redo the process if persisted. Sometimes multiple action is required.



# SAP: Unable to click button on top of SAP application

**Issue:** Unable to click menu button on top of SAP application

**myREQUEST Reference:** https://myrequest.pli-petronas.com/Analyst/Forms/Open/c23295d9-b4fb-b7c3-d7e1-88e574b0fc11?viewId=92833356-c08c-30de-ff80-9e177edfc9be

<img width="595" height="400" alt="image" src="https://github.com/user-attachments/assets/3644f0d4-59a9-4fbf-8f0b-ff48af536ddf" />

**Method 1 Resolution:**
* Remote to user's laptop.
* In the _**Search Menu**_, navigate for _**SAP GUI Configuration**_ and launch it.
<img width="592" height="263" alt="image" src="https://github.com/user-attachments/assets/790cdd29-254a-4073-9889-5b85bb11e30c" />

* Once launched, in the _**Visual Design**_, click on _**Theme Settings**_ > **Select Theme** to _**SAP Signature Theme**_ or as preferred> Click _**Apply**_.
<img width="666" height="508" alt="image" src="https://github.com/user-attachments/assets/fb27fe5f-d21d-4830-952d-176d970fd9fc" />

* Else, perform _**Method 2**_ as below.

**Method 2 Resolution:**
* Re-install the **SLC** into user's laptop remotely as per 
 <a href="https://petronas.sharepoint.com/teams/pliasiabt/Shared%20Documents/Forms/AllItems.aspx?id=%2Fteams%2Fpliasiabt%2FShared%20Documents%2FPLI%20Asia%20BT%20%2D%20IT%20Operation%20%26%20Support%20Unit%2F6%2E0%20Knowledge%20Transfer%2FSAP&viewid=724a6b4c%2De2de%2D49f1%2Db124%2D142a25a07dbd&FolderCTID=0x0120004FCB65A3547C574FB9CCE4349A9ED125&ovuser=3b2e8941%2D7948%2D4131%2D978a%2Db2dfc7295091%2Cnurhuda%2Eshah%40pli%2Dpetronas%2Ecom&OR=Teams%2DHL&CT=1760333175863&clickparams=eyJBcHBOYW1lIjoiVGVhbXMtRGVza3RvcCIsIkFwcFZlcnNpb24iOiI0OS8yNTA4MjgxNzkxMiIsIkhhc0ZlZGVyYXRlZFVzZXIiOmZhbHNlfQ%3D%3D" target="_blank">PLI ASIA BT SharePoint</a>
* Download the ZIP File and extract it.
<img width="619" height="241" alt="image" src="https://github.com/user-attachments/assets/ffe60f5d-843c-492a-b8be-9efaa83b9e62" />

* Once extracted, install the 'SAPSetupSLC02_29-80001954.EXE'
<img width="619" height="241" alt="image" src="https://github.com/user-attachments/assets/ed1e1d2f-ec24-4d47-820b-694db1bb3e4f" />

* Once completed, close and relaunch the SAP application.
* On the bottom right corner of the screen, navigate for SAP Secure Login Client.
* Launch it, right click on the Kerberos Token and tick 'Use Profile for SAP Applications'
* Right click on the SLSPTN and Log in > User to enter his detail

Get user to re-access SAP.

# SAP: Unable to login 'Token and Certificate Information'