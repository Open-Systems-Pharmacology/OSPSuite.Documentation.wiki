# Important Note Regarding User Template Database migration from 7.3 to 7.4 and above

**Note:** This is only relevant if you have saved some building block as templates in the user template database in the version 7.3 or earlier of PK-Sim. The first step of the conversion requires version 7.3 installed on your machine and should therefore be performed **BEFORE** updating to 7.4. 

## Why is a manual conversion required?
Starting with version 7.4 of the Open Systems Pharmacology Suite, and more specifically of PK-Sim, a new database system was introduced to enable 64-bit support. 

Until version 7.3, the user template database was implemented using a Microsoft Access Database. Starting with 7.4 and the migration to a 64 bit only version of PK-Sim, Microsoft Access is not supported anymore. As a result, no automatic conversion could be implemented.

## How to convert

### Import all templates into a project
1. Open PK-Sim Version 7.3
1. Right click on the `Individuals` folder in the building block explorer and select `Load from Tempalte...`
![image](https://user-images.githubusercontent.com/1041237/43412659-ec9e6d74-93fb-11e8-8288-d646f47df556.png)
1. If a message is shown indicating that no template is available in the template database, proceed with the next folder. 
1. Otherwise, select all `Individual` building blocks available under the `User Templates` node. 
![image](https://user-images.githubusercontent.com/1041237/43412926-a4fed00c-93fc-11e8-8539-5bb8d5775511.png)
1. Click OK. This will import all template individuals in your project
1. Repeat the same procedure with all remaining building block types (Populations, Compounds, Formulations, Administration Protocols, Events and Observed Data)

At that stage, you should have a PK-Sim project containing all building blocks that were previously saved as template in the database. Save the project. Please remember the location as you will need to load the project in the next steps. Close PK-Sim

### Install PK-Sim 7.4
1. Once the project with all templates has been created, you can now safely update PK-Sim to the latest version 7.4. Simply install the new OSPSuite Setup.

### Export all templates in the new template database
1. Open PK-Sim 7.4
2. Load the project with all templates created previously
3. Open the `Individuals` folder. Select all individuals with the mouse holding the SHIFT key.
4. Right click on the selected individuals and select `Save as Template...`

![image](https://user-images.githubusercontent.com/1041237/43413568-65a68ae2-93fe-11e8-80da-b49a78567952.png)

5. Repeat the same procedure with all remaining building block types (Populations, Compounds, Formulations, Administration Protocols, Events and Observed Data)


At that stage, your template database was fully converted from 7.3 to 7.4. Well done!
