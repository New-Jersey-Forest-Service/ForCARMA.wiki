## FVSOut Files:

After running your FVS projections, you'll have an FVSOut database. From your FVSOut database, you can create a .csv file that will work in the Averaging automation/executable file explained below. You will need the MgmtID column from the FVS_Cases table, and the StandID, Year, and Total_Stand_Carbon columns from the FVS_Carbon table. You can do this directly in FVS or use the below code in SQLite to create the table and export it as a .csv file.

CREATE TABLE FVSOut_Carbon AS

SELECT FVS_Cases.MgmtID, FVS_Carbon.StandID, FVS_Carbon.Year, FVS_Carbon.Total_Stand_Carbon

FROM FVS_Cases, FVS_Carbon

WHERE FVS_Cases.CaseID = FVS_Carbon.CaseID

## Automations/Executables:

### Average Carbon Coefficient:

This executable calculates the average carbon coefficient by MgmtID (in our case, forest type group), by Year.
To run this executable you will need 2 files –
* Average.exe
* FVSOut_[insert_scenario_name_here]Carbon.csv (Caution! This file may have a different name! This .csv file is a combination of the FVS_Carbon & FVS_Cases tables from the FVSOut file. It includes 4 columns: MgmtID, StandID, Year, Total_Stand_Carbon)

This executable is run within the command line. You will need to run your Lab Conditions files first, then your scenario files (you will need both sets of averaged carbon coefficients to run the net carbon calculation executable). The command to produce the scenario output are:
* average.exe FVS_Out_LabCarbon.csv > LabConditions_AvgCarbon.csv
* average.exe FVS_Out_ScenarioCarbon.csv > Scenario_AvgCarbon.csv

Where AvgCarbon_FVSOut.csv is the file that will have the average carbon coefficient by MgmtID, by Year. You can name your export file whatever you want, as long as it ends in ‘.csv’

### Net Carbon Calculation:

This executable calculates net carbon for singular or multiple management and/or risk scenarios.
To run this executable you will need 5 files:
* Scenario_carbon.exe
* ScenarioAcres.csv (this file will include MgmtID, Year, Total Acres for each MgmtID, and Acres impacted by the scenario)
* Scenario_AvgCarbon.csv (this is the .csv file you created using the averaging executable! Remember, you might have given it a different name!)
* LabConditions_AvgCarbon.csv (This file is also a result of the averaging executable – it will be the very first one you do. When you create your net carbon file for your baseline, in our case known as “Lab conditions” you will include the same .csv Average Carbon file with the same data, but different names. One will be “LabConditions_Carbon.csv” and the other will be your “Scenario_Carbon.csv” (otherwise known as AvgCarbon_FVSOut.csv from our first executable example))
* ForestTypeGroup.csv (this file gives definitions that relate the MgmtID’s to forest type groups. The contents of this file may change depending on how you are stratifying/organizing your data!)

This executable is run within the command line. The commands to produce the scenario output are:
* scenario_carbon.exe ScenarioAcres.csv LabConditions_AvgCarbon.csv Scenario_AvgCarbon.csv ForestTypeGroup.csv > NetCarbon_Scenario.csv

Where NetCarbon_Scenario.csv is the file that will have your outputs: scenario carbon, non-scenario carbon, and net carbon. You can name your export file whatever you want, as long as it ends in ‘.csv’

Once Net Carbon is calculated for your scenario, you can sum the net carbon metrics across individual years (add all MgmtID net carbons for 2024 together, 2029 together, so on and so forth), and graph them against the Lab Conditions net carbon numbers to see the impact the scenario has compared to the lab conditions.


## Lab Conditions

We first conducted a “baseline” run in FVS that can be compared with all other forest management and risk runs. This baseline, which we’re calling our “Lab Conditions”, demonstrates forests growing with no risk factors like insect or disease outbreaks, harvesting, development, wildfire, drought, heat waves, high winds, or any human intervention or other risks that could negatively influence forest health, productivity, or function. Therefore, the lab conditions represent carbon levels that cannot be achieved in nature.  

### Within FVS  

For each FIA forest type group, inventory data is projected from data collection years 2017-2021 to a common starting year, 2024, and then out to the year 2050 with no active forest management simulated within FVS. We utilized 5-year reporting intervals, plus the years 2030 & 2050 (for Global Warming Response Act reporting comparisons). The regeneration model (.kcp) was utilized in this run.

### Run Details / Assumptions Made
* This run utilized total acres for each forest type group across the state


### Yield Curve 
![image](https://github.com/user-attachments/assets/7da1908d-3068-43d2-9bbb-0d45116aeeb6)



## Development
This run simulates development of forested land on privately owned land across the state.

### Within FVS 
FVS was not used for the forest management portion of this scenario. We only utilized the existing “Lab Conditions” coefficients for this scenario and assumed an entire loss of forested acreage as a result of forest development into the future. We aren't managing land in this scenario, so there are no additional forest management-based carbon coefficients to go with the lab conditions carbon coefficients.

### Run Details / Assumptions Made
* Since we applied this scenario to private forest lands (most likely to be developed), we proportioned the number of developed acres per year by forest type group so we would know how many acres to "develop" in each forest type group in each year
* We excluded more wetlands-centric forest type groups (oak/gum/cypress & elm/ash/cottonwood) from this scenario as wetlands are unlikely to be developed 
* Acreage .csv file includes how many acres were actually developed (NOT the residual acres!)
* To get an appropriate rate of development, we used data from Lathrop & Hasse’s [2016](https://scholarship.libraries.rutgers.edu/esploro/outputs/report/991031549947104646) and [2020](/https://www.nj.gov/gspt/pdf/Reports/Rowan_RutgersCHANGINGLANDSCAPES2010OpenSpaceReport.pdf) papers, where they reported the annual acres of forest land converted to non-forest uses from 2007-2012 (T4; 3,894 ac forest conversion annually) and 2012-2015 (T5; 4,209 ac annually). The number of acres developed during these two time periods were averaged together (average = 4,051 acres) and implemented in our modeling effort as the average forested acres lost to development each year in New Jersey. 
* We recognize that this data is likely not representative of present-day land conversion/development in the state, but it is the most recent and localized data available. 
* We also recognize that by averaging the two development rates together and applying the result to each year from 2024 to 2050, we are implying that the rate of development is linear over time, which is not realistic.

### Yield Curves
![image](https://github.com/user-attachments/assets/bf778449-5a9b-4751-b9fb-e7f895594816)



## Private Lands Stewardship Program
For this scenario, we looked specifically at privately owned acres that are enrolled in our NJFS Forest Stewardship and/or Farmland Assessment Programs. “Non-appurtenant woodland” is acreage composed of woodland which qualified for Farmland Assessment by meeting all statutory requirements with respect to income, acreage, years actively devoted to agricultural use, and compliance with an approved woodlot management plan.  We utilized non-appurtenant acres within privately owned forests in our programs for this run as these acres are the most likely to have forest management occurring. 

### Within FVS  
We implemented a thinning throughout a diameter at breast height (DBH) range by a specific volume per acre per year for the forest management prescription. The DBH range was 12-20 inches (the size of trees most commonly cut on private lands according to NJFS Private Lands staff and analysis of Forest Stewardship Plans/Woodland Management Plans) across all tree species. A minimum harvest level of 6 cubic feet per acre per year was therefore prescribed and modeled.

### Run Details / Assumptions Made
*	In this scenario, we assume that is the harvesting on all private lands is .06 cords/acre/year or 6 cubic feet of wood (one cord is equal to 128 cubic feet, measured as a pile 8 feet long, 4 feet high and 4 feet wide, to exclude air space we assumed 90 cubic feet per cord).  
*	We acknowledge that harvesting .06 cords of wood per acre per year is not implemented on every privately owned forested acre and is definitely not the only type of forest management being implemented on private forest lands in New Jersey. However, until further information is incorporated, this will be the first attempt at incorporating a private lands forest management scenario. 
*	This forest management scenario is based on data from our Private Lands Forest Stewardship and Farmland Assessment Programs, where we can see that private landowners harvest an average of .06 cords of wood per acre per year

### Yield Curves
Yield curve coming soon!

## Prescribed Burn
In this scenario, we incorporate the New Jersey Forest Fire Service goal of prescribed burning 20,000 acres across New Jersey each year. The 20,000 acre goal is inclusive of both forest and grassland prescribed burns.

### Within FVS  
* Prescribed burn was implemented before green-up (fall burns yield the same coefficients in our forest type groups), with regeneration .kcp  turned on, on a 7-year burning rotation; 
* Prescribed burn was only applied to forest type groups 160 (Loblolly/Shortleaf) & 400 (Oak/Pine) because they are the most common forest type groups to be prescribed burned; 
* Prescribed burn implementation starting year 2024, 5-year reporting cycle plus 2030 & 2050 (for GWRA reporting comparisons)

### Run Details / Assumptions Made
* The NJ Forest Fire Service has a goal of prescribed burning 20,000 acres per year (forest lands AND grasslands!)
* Based on NJFFS data from the 2024 burn season, acreage burned was proportioned between the two forest type groups (Forest Fire does not keep records of what forest types each burn is performed in, so we made the assumption that forested prescribed burns occurring in northern NJ were happening in the Oak/Pine forest type group, and that burns occurring in central and southern NJ were occurring in both forest type groups)
* Knowing that the RxB goal is 20,000 acres and the average prescribed burn rotation length in New Jersey is about 7 years, we implemented one 7-year rotation where we burn 140,000 acres in year 1 (2024) and every 7 years following. We did it this way so that we wouldn't have 7 batches of different RxB coefficients.

### Yield Curves
![image](https://github.com/user-attachments/assets/1d7be783-5caa-46cb-b8e7-bb200eea6063)



## Wildfire
On average, New Jersey sees approximately 7,000 acres of wildfire each year. The forested acreage burned every year in wildfires differs depending on conditions, and acres burned can be well above or below the 7,000 acre threshold. Since FVS cannot simulate wildfires, we adapt the prescribed burn implementation to reflect wildfire conditions.

### Within FVS  
* Wildfire implemented at 80 degrees F with winds at 20 mph (there is no wildfire option for simulation in FVS. We simulate wildfire as a prescribed burn, but change the wind, moisture, temperature, and percent of stand area burned to mirror standard NJ wildfire conditions)
* 3 different wildfire runs were implemented, each with wildfires occurring at different years (2029, 2039, 2049) so that we have appropriate carbon coefficient for the beginning, middle, and end of our reporting cycle; 
* Starting year 2024, 5-year reporting cycle plus 2030 & 2050 (for GWRA reporting comparisons)

### Run Details / Assumptions Made
* 3 different wildfires implemented in 3 different FVS runs- one in 2029, one in 2039, and one in 2049
* Coefficients from each fire were applied to surrounding years (2029 coefficients applied to 2024-2034; 2039 coefficients applied to 2035-2046; 2049 coefficients applied to 2047-2058)
* Acreages were taken from historic wildfire data (1988-2023) and applied forward. (ex: 2024 wildfire used 1989 fire acres, 2030 wildfire used 1995 acres, etc.)
* Only forest type groups 160 & 400 had wildfires applied to them
* Historic wildfire data collected by researcher Inga La Puma was split between northern, central, and southern NJ (All northern NJ wildfires assumed to have occurred in Oak/Pine forest type group; wildfires occurring in central and southern NJ had acres split between the Oak/Pine and Loblolly/Shortleaf Pine forest type groups)

### Yield Curves
![image](https://github.com/user-attachments/assets/abc9036d-d5f8-4a10-b149-884a710df5f3)



## Business As Usual
New Jersey’s forests are being consistently impacted by disturbances such as development, wildfires, insect and disease, and forest management. This scenario aims to combine the impacts of disturbances that tend to happen simultaneously in New Jersey’s forests and will be used to better look at carbon tradeoffs in future mitigation and management planning. 

### Run Details / Assumptions Made
* To calculate net carbon, combined all carbon .csv and then all acreage .csv files for development, prescribed burn, and wildfire scenarios together into individual .csv files to run the net carbon executable
* Since all of these scenarios were run individually in FVS, the results from each risk scenario are occurring as if each risk is happening singularly, with nothing else (disturbance, management, etc.) occurring on the landscape at the same time. If these scenarios were able to be combined within FVS (they are not), carbon coefficients might be lower, as forest stands would likely be more impacted with multiple risk factors occurring at a time, or through time within the same stand.

### Yield Curves
![image](https://github.com/user-attachments/assets/ed57c69b-90da-44b2-9f2a-ad4f1cc1e591)






