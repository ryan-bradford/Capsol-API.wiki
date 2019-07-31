### User Story: 
As a homeowner, I need to be able to sign my house up and add my home information so that I can be considered to receive panels.

---

### Identifier: 
UC4<br>
### Use Case Name: 
Homeowner Signs Up House for Panels<br>
### Purpose/Goal: 
Allow a homeowner to sign up their house for panels.<br>
### Version: 
1.0<br>
### Status: 
Pending<br>
### Perspective: 
System To-Be<br>
### Level: 
Detailed<br>
### Frequency: 
Daily<br>
### Duration: 
Minutes

---

### Description: 
The homeowner wishes to add solar panels to their home for free. They will be willing to send some percent of their solar savings to Solar Investments. 

---

### Pre-Conditions:
Homeowner owns a home with a valid address.<br>
Homeowner's home can have solar panels installed on it.

---

### Basic Path:
1. Homeowner views the home panel estimation page.<br>
2. Homeowner enters address if this information is not stored already.<br>
3. Homeowner waits for the system to calculate the financially optimal solar panel plan using a call to a Google Sunroof API.<br>
4. Homeowner views the details of the financially optimal green tech option for their property.<br>
5. Homeowner selects this option and adds additional personal and housing information.<br>
6. Homeowner waits for the website to validate that the user owns a real home and that their personal background is sound.<br>
7. Homeowner confirms their commitment to receiving panels.

---

### Variations:

Homeowner's home is not able to be estimated either due to not enough data about the weather conditions in that area or due to an invalid address. They will be politely denied a plan.<br>
Homeowner does not like the company-calculated plan and must wait until another option is more beneficial.

---

### Post-Conditions:

Homeowner's home is connected to an investor.
Homeowner should expect a confirmation or notification outlining next steps.

Open Issue(s): https://github.com/ryan-bradford/solar-investment/issues/13
---------------------------------------------------------------------------------------------------------
### [Activity Diagram](https://github.com/ryan-bradford/solar-investment/wiki/Activity-Diagram-%234)<br>
### [Additional Information](https://github.com/ryan-bradford/solar-investment/wiki/Additional-Information-%234)