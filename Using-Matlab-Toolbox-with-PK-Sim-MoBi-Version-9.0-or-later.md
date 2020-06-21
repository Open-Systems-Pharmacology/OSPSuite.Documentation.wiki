Starting with the OSP Suite Release 9 Matlab-Toolbox development and support was stopped.

However it is still possible to use the latest available Matlab-Toolbox with PK-Sim and MoBi.

# Preparation

1. Install Matlab-Toolbox from https://github.com/Open-Systems-Pharmacology/Matlab-Toolbox/releases/latest 

2. Create a shortcut for starting PK-Sim in **development mode**

    a. Start Windows Explorer and go to PK-Sim installation folder.<br>
       Default location is **C:\Program Files\Open Systems Pharmacology\PK-Sim X.Y** <br>
       (e.g. **C:\Program Files\Open Systems Pharmacology\PK-Sim 9.0**)

    b. Right click on _PKSim Application_ and select `Copy`
![](https://user-images.githubusercontent.com/25061876/85222707-c267e100-b3bd-11ea-9343-78694ca5bd3e.png)

    c. Switch to your desktop, right click on it and select `Paste shortcut`
![](https://user-images.githubusercontent.com/25061876/85222748-0529b900-b3be-11ea-8f6b-291d0c39e233.png)

    d. Right click on the created shortcut icon and select `Properties`<br>
![](https://user-images.githubusercontent.com/25061876/85222799-4a4deb00-b3be-11ea-9d45-81752090bf9f.png)

    e. In the properties Window, go to the end of the `Target` input field and **enter a blank** followed by `/dev`
     Then confirm with OK<br>
![](https://user-images.githubusercontent.com/25061876/85222892-d2cc8b80-b3be-11ea-8d89-441bd7cb1633.png)<br><br>
     From now on you can start PK-Sim in development mode by double-clicking on the created shortcut

3. Create a shortcut for starting MoBi in **development mode** (same steps as for PK-Sim - but now for MoBi).<br>
 Default location for MoBi is **C:\Program Files\Open Systems Pharmacology\MoBi X.Y** <br>
       (e.g. **C:\Program Files\Open Systems Pharmacology\MoBi 9.0**)

# Exporting PK-Sim or MoBi models for the Matlab-Toolbox

1. Start PK-Sim or MoBi in the development mode by double clicking on one of the "development mode" shortcuts created as explained above.
2. Right click on a simulation and select `Export SimModel Xml (Developer only)...` 
![](https://user-images.githubusercontent.com/25061876/85223058-31ded000-b3c0-11ea-8ee6-39ee650c5ce4.png)