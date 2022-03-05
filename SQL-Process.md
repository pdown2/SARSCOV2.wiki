Proof of Concept for Timeline Development

For the timeline and store development I used MSSQL Server. This method uses a 3 USP and DSQL to create usable tables and views.

USP_AuthorStartDate - Create Table [dbo.STAMPpositive] this table contains the self identified positive post.

USP_symptomsDATE – splits symptoms into those with dates and those without dates:
     STAMPsymptomsSim[X]
     STAMPsymptomsNODATE
     STAMPsymptomsDATE

Date difference between author self identification and symptom comment is in [VW_ProofofConcept_Date_Diffs], this will need to be separated into Symptoms.

USP_symptomsDATE_Views – creates an individual Sim DateDiff view:
     VW_ProofofConcept_Date_Diffs_Sim[ X ]

![image](https://user-images.githubusercontent.com/70731985/156899398-26774f8b-fabb-47b9-b440-c296187186b8.png)

Taking the approach for using MSSQL Server provides an easily access RDBMS store that can be linked to Power BI to produce visuals and do analysis with common Microsoft tools.

![image](https://user-images.githubusercontent.com/70731985/156899414-c8561066-7d8d-4db8-9d5a-570569acc171.png)

Python visualization can also be used to powerful visualizations.

![image](https://user-images.githubusercontent.com/70731985/156899429-8298f7ab-8198-4f52-82b7-9822a8d3912f.png)



