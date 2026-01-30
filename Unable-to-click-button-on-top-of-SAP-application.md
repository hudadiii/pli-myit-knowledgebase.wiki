### SAP: Unable to click button on top of SAP application

Issue: Unable to click menu button on top of SAP application

<img width="595" height="400" alt="image" src="https://github.com/user-attachments/assets/3644f0d4-59a9-4fbf-8f0b-ff48af536ddf" />

## Method 1
**Resolution:**
* Remote to user's laptop.
* Change the Theme Settings of the SAP via SAP GUI Configuration to SAP Signature Theme
* User able to click on the required buttons.

## Method 2
**Resolution:**
* Re-install the SLC into user's laptop remotely as per 
 <a href="https://petronas.sharepoint.com/teams/pliasiabt/Shared%20Documents/Forms/AllItems.aspx?id=%2Fteams%2Fpliasiabt%2FShared%20Documents%2FPLI%20Asia%20BT%20%2D%20IT%20Operation%20%26%20Support%20Unit%2F6%2E0%20Knowledge%20Transfer%2FSAP&viewid=724a6b4c%2De2de%2D49f1%2Db124%2D142a25a07dbd&FolderCTID=0x0120004FCB65A3547C574FB9CCE4349A9ED125&ovuser=3b2e8941%2D7948%2D4131%2D978a%2Db2dfc7295091%2Cnurhuda%2Eshah%40pli%2Dpetronas%2Ecom&OR=Teams%2DHL&CT=1760333175863&clickparams=eyJBcHBOYW1lIjoiVGVhbXMtRGVza3RvcCIsIkFwcFZlcnNpb24iOiI0OS8yNTA4MjgxNzkxMiIsIkhhc0ZlZGVyYXRlZFVzZXIiOmZhbHNlfQ%3D%3D">PLI ASIA BT SharePoint</a>

* Close and relaunch the SAP application.
* On the bottom right corner of the screen, navigate for SAP Secure Login Client.
* Launch it, right click on the Kerberos Token and tick 'Use Profile for SAP Applications'
* Right click on the SLSPTN and Log in > User to enter his detail

Get user to re-access SAP.