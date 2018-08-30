# Important Note Regarding User Template Database migration from 7.3 to 7.4 and above

**Note:** This is only relevant if you have saved building blocks as templates in the user template database in version 7.3 or earlier of PK-Sim. The first step of the conversion requires version 7.3 installed on your machine and should therefore be performed **BEFORE UPDATING TO 7.4**. 

## Why is a manual conversion required?
As of version 7.4 of the Open Systems Pharmacology Suite, and more specifically PK-Sim, a new database system was introduced to enable 64-bit support. 

Up to and including version 7.3, the user template database was implemented using a Microsoft Access Database. With the migration to a `64 bit only` version of PK-Sim, Microsoft Access is no longer supported. As a result, automatic conversion is not possible.

## How to convert

### Import all templates into a 7.3 project
1. Open PK-Sim Version 7.3
1. Right click on the `Individuals` folder in the building block explorer and select `Load from Template...`

![image](https://user-images.githubusercontent.com/1041237/43412659-ec9e6d74-93fb-11e8-8288-d646f47df556.png)

3. If a message is shown indicating that no template is available in the template database (in other words: if there is no template saved for this building block type), proceed with the next building block folder (`Populations`). 
4. Otherwise, select all `Individual` building blocks available under the `User Templates` node (select with the mouse  holding the SHIFT key). 

![image](https://user-images.githubusercontent.com/1041237/43412926-a4fed00c-93fc-11e8-8539-5bb8d5775511.png)

5. Click OK. This will import all template individuals into your project
6. Repeat the same procedure with all remaining building block folders (Populations, Compounds, Formulations, Administration Protocols, Events and Observed Data)

At this stage, you should have a PK-Sim project containing all building blocks that were previously saved as templates in the database. Save the project. Please remember the location as you will need to load the project in the next steps. Close PK-Sim.

### Install PK-Sim 7.4
1. Once the project with all templates has been created, you can now safely update PK-Sim to the latest version 7.4. Simply install the new OSPSuite Setup.

### Export all templates in the new template database
1. Open PK-Sim 7.4
2. Load the project with all templates created previously
3. Open the `Individuals` folder. Select all individuals with the mouse holding the SHIFT key.
4. Right click on the selected individuals and select `Save as Template...`

![image](https://user-images.githubusercontent.com/1041237/43413568-65a68ae2-93fe-11e8-80da-b49a78567952.png)

5. Repeat the same procedure with all remaining building block folders (Populations, Compounds, Formulations, Administration Protocols, Events and Observed Data)


Your template database is now fully converted. Well done!
