## USDA Forest Service Forest Inventory & Analysis (FIA)

The USDA Forest Service collects forest inventory at permanent forest plots located across the country. In New Jersey, we have FIA plots inventoried at 2x intensity on a 5-year rolling schedule (1/5 of the state’s FIA plots are inventoried each year). We have 715 plots total, approximately 1 plot per every 3,000 acres. 

For this project, we downloaded our state’s FIA database and queried out our most recent FIA 5-year data cycle (2015-2019) using SQLiteStudio (3.3.2). Using the conditions tables, we ensured that the FVS_StandInit_Cond, FVS_PlotInit_Plot, and FVS_TreeInit_Cond all aligned with the chosen data years, and then exported the database to be projected in the Forest Vegetation Simulator (FVS). 

## USDA Forest Service Forest Vegetation Simulator (FVS)

According to the USDA Forest Service, "the Forest Vegetation Simulator (FVS) is a forest growth simulation model. It simulates forest vegetation change in response to natural succession, disturbances, and management. It recognizes all major tree species and can simulate nearly any type of management or disturbance at any time during the simulation. Outputs include tree volumes, biomass, density, canopy cover, harvest yields, fire effects, and much, much more." Essentially, this simulates forest stand growth and projects it into the future. For the purpose of the ForCARMA project, we are focusing on the forest carbon outputs from New Jersey-specific forest management, disturbance, and business as usual projections. This model is intended to be used by forest managers with silvicultural knowledge. 

For more information on FVS, how to download it, and how to use it, check out this link: https://www.fs.usda.gov/fvs/

### How we use FVS in our modeling effort
In order to run our model, we had to accomplish several objectives using the USDA Forest Service Forest Vegetation Simulator (FVS). Our first step was to organize and query USDA Forest Service Forest Inventory and Analysis (FIA) data for use in FVS. This involved pulling New Jersey FIA data from the most recent inventory cycle (2015-2019). We projected all the FIA data to a common starting year (2023), and then created a variety of different forest management and risk runs in which we’d like to compare the carbon impacts of. We developed our own regeneration model for New Jersey (currently no full-establishment model for the Northeast Region) to capture future forest conditions more accurately. We projected our forest management runs out to the year 2050 and had the program report data on 5-year intervals (2023, 2028, 2033, 2038, 2043, 2048) with additional reporting years of 2030 and 2050 to capture target years for NJ greenhouse gas emissions goals. Once the projections were completed, we utilized data from the FVS carbon table outputs to integrate carbon coefficients from reporting years into the overall model. 

## kcp Files

* Regeneration Model – Full establishment model for the Northeast Region created for New Jersey based on relative density (RDI) 

* [Southern Pine Beetle Model](https://www.fs.usda.gov/foresthealth/applied-sciences/fvs-models/fvs-southernpinebeetle-em.shtml) (we use the SPB_Mtn.kcp version) 

* [Spongy (Gypsy) Moth Model](https://www.fs.usda.gov/foresthealth/applied-sciences/fvs-models/fvs-gypsymoth-em.shtml) (we use the GM_NE_1985.kcp version) 

* Private Lands (adapted from ["Thin to a Cubic Foot Target" kcp](https://www.fs.usda.gov/fvs/software/addfiles/MinHarv.exe )) 

