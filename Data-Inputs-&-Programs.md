## USDA Forest Service Forest Inventory & Analysis (FIA)

The USDA Forest Service Forest Inventory and Analysis (FIA) program collects, processes, analyzes and reports on data necessary for assessing the extent and condition of forest resources across the United States. The program delivers current, consistent, and credible information about the status of forests and forest resources by continually collecting and analyzing data about US forests and the values they provide. FIA  1) collects annualized data relating to forest resources, health, and ownership, 2) collects and analyzes a consistent core set of ecological data on all forests to view trends over time, and 3) utilizes new and emerging technologies to acquire data through remote sensing and field activities.

For more information on the FIA program, check out this link: https://www.fs.usda.gov/research/programs/fia 

In New Jersey, we have FIA plots inventoried at 2x intensity on a 5-year rolling schedule (1/5 of the state’s FIA plots are inventoried each year). We have 715 plots total, approximately 1 plot per every 3,000 acres. 

For this project, we downloaded our state’s FIA database and queried out our most recent FIA 5-year data cycle (2015-2019) using SQLiteStudio (3.3.2). Using the conditions tables, we ensured that the FVS_StandInit_Cond, FVS_PlotInit_Plot, and FVS_TreeInit_Cond all aligned with the chosen data years, and then exported the database to be projected in the Forest Vegetation Simulator (FVS). 

To download your state's FIA data, visit this link: https://apps.fs.usda.gov/fia/datamart/datamart.html

## USDA Forest Service Forest Vegetation Simulator (FVS)

The Forest Vegetation Simulator (FVS) is a forest growth simulation model. It simulates forest vegetation change in response to natural succession, disturbances, and management. It recognizes all major tree species and can simulate nearly any type of management or disturbance at any time during the simulation. Outputs include tree volumes, biomass, density, canopy cover, harvest yields, fire effects, and much, much more. Essentially, this model simulates forest stand growth and projects it into the future. For the purpose of the ForCARMA project, we are focusing on the forest carbon outputs from New Jersey-specific forest management, disturbance, and business as usual projections. This model is intended to be used by forest managers with silvicultural knowledge. 

For more information on FVS, how to download it, and how to use it, check out this link: https://www.fs.usda.gov/fvs/

To take the FVS self-paced training, check out this link: https://www.fs.usda.gov/fvs/training/selfpaced.shtml

**DISCLAIMER: FVS will not alert you if you've simulated unrealistic management actions!! Only trained forestry professionals equipped to recognize appropriate input data and recognize when solutions/output indicate issues in input data or projections.**

### How we use FVS in our modeling effort
In order to run our model, we had to accomplish several objectives using the USDA Forest Service Forest Vegetation Simulator (FVS). Our first step was to organize and query USDA Forest Service Forest Inventory and Analysis (FIA) data for use in FVS. This involved pulling New Jersey FIA data from the most recent inventory cycle (2015-2019). We projected all the FIA data to a common starting year (2023), and then created a variety of different forest management and risk runs in which we’d like to compare the carbon impacts of. We developed our own regeneration model for New Jersey (currently no full-establishment model for the Northeast Region) to capture future forest conditions more accurately. We projected our forest management runs out to the year 2050 and had the program report data on 5-year intervals (2023, 2028, 2033, 2038, 2043, 2048) with additional reporting years of 2030 and 2050 to capture target years for NJ greenhouse gas emissions goals. Once the projections were completed, we utilized data from the FVS carbon table outputs to integrate carbon coefficients from reporting years into the overall model. 

## kcp Files

FVS is a family of forest growth simulation models. It is a system of highly integrated analytical tools that is based upon a body of scientific knowledge developed from decades of natural resources research and experience. Since the development of the first model for northern Idaho in 1973, FVS has evolved into a collection of “variants” which represent different geographic areas across the country. New Jersey utilizes the Northeast variant within FVS.

FVS answers questions about how forest vegetation will change in response to natural succession, disturbances, and proposed management actions. Extensions to the base model are available to assess the effects of insects, disease, and fire. The Fire & Fuels Extension (FFE) includes live tree, dead tree, down dead wood and forest floor biomass information, which can be used to estimate changes in carbon stocks over time.
The models take one of two forms: (1) FVS model extensions, which are integrated into and interact directly with the base FVS model, or (2) keyword component (kcp) files. Sets of FVS keywords may be saved so you do not have to re-create them each time you start an FVS simulation. These files are called keyword component files, or "addfiles". They may be added to a simulation by simply reading them into the simulation.

For more information, check out this link: https://www.fs.usda.gov/fvs/whatis/index.shtml

In New Jersey, we utilize the Southern Pine Beetle .kcp and the Gypsy Moth (currently referred to as Spongy Moth) .kcp to simulate and project randomized insect outbreaks in our state. These two .kcps were developed by the US Forest Service for use in various regions around the country. The Northeast variant does not have a full-establishment model, meaning that its projections do not take tree or stand regeneration into account. To get more accurate results, our team created a .kcp file (Regeneration Model) to instruct FVS to account for natural tree regeneration in our projected stands. Our regeneration model is currently based on stand density index by forest type group (using Forest Inventory and Analysis forest type groups). Our team also created a .kcp file to simulate private lands forest stewardship, based on data collected by our Private Lands Stewardship Program in the NJ Forest Service. 

We acknowledge that these .kcp files do not necessarily represent what is or will be happening on the ground in our state’s forests. The Gypsy Moth and Southern Pine Beetle event monitors are randomized, and do not take past outbreaks int account. Looking at past defoliation data within the state and comparing it to older data projected forward, we can see that FVS generally under-predicts insect damage, at least in New Jersey. There are many different forms that a regeneration model could take in New Jersey, and we consider this model a work in progress. The private lands kcp file is only representative of management that has occurred on privately owned forest lands within our state’s Forest Stewardship program. It is not reflective of all forest management happening on all privately owned lands throughout the state.


### ForCARMA .kcp files
* Regeneration Model – Full establishment model for the Northeast Region created for New Jersey based on relative density (RDI) 

* [Southern Pine Beetle Model](https://www.fs.usda.gov/foresthealth/applied-sciences/fvs-models/fvs-southernpinebeetle-em.shtml) (we use the SPB_Mtn.kcp version) 

* [Spongy (Gypsy) Moth Model](https://www.fs.usda.gov/foresthealth/applied-sciences/fvs-models/fvs-gypsymoth-em.shtml) (we use the GM_NE_1985.kcp version) 

* Private Lands (adapted from ["Thin to a Cubic Foot Target" kcp](https://www.fs.usda.gov/fvs/software/addfiles/MinHarv.exe )) 

