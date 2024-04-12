## Lab Conditions

We first conducted a “baseline” run in FVS that can be compared with all other forest management and risk runs. This baseline, which we’re calling our “Lab Conditions”, demonstrates forests growing with no risk factors like insect or disease outbreaks, harvesting, development, wildfire, drought, heat waves, high winds, or any human intervention or other risks that could negatively influence forest health, productivity, or function. Therefore, the lab conditions represent carbon levels that cannot be achieved in nature.  

### Within FVS  

For each FIA forest type group, inventory data is projected from data collection years 2015-2019 to a common starting year, 2023, and then out to the year 2050 with no active forest management simulated within FVS. We included data summaries from the FVS Carbon table outputs to get the proper carbon coefficients for the creation of our yield curves (short tons/acre). 

### FVS Output Methodology 

Carbon coefficients across each forest type group were averaged by reporting year to get a single average carbon coefficient per forest type, per year (short tons/acre). These coefficients were then applied to all forestland acres across all forest type groups for a total of 1,974,102 acres. Acreage for each forest type group in each year was multiplied by the lab conditions carbon coefficient to get net carbon (short tons/acre). Net carbon for each forest type group for each reporting year were then added together to get total net carbon per reporting year (short tons/acre). 

### Calculation (for each reporting year)  

Net Carbon = (ClabF1 * AnonF1) + (ClabF2 * AnonF2) + (ClabF3 * AnonF3)… (ClabFN * AnonFN) 

Where: 

ClabFn = lab conditions carbon coefficient for forest type n 

AnonFn = non-managed acres for forest type n 

N = total # of Forest type groups 

 

### Yield Curve 
![LabConditions](https://github.com/New-Jersey-Forest-Service/ForCARMA/assets/101826099/e70febf8-00e9-4d51-85bd-52f618924698)


## Development

For the development scenario, we used data from Lathrop & Hasse’s [2016](https://scholarship.libraries.rutgers.edu/esploro/outputs/report/991031549947104646) and [2020](/https://www.nj.gov/gspt/pdf/Reports/Rowan_RutgersCHANGINGLANDSCAPES2010OpenSpaceReport.pdf) papers, where they reported the annual acres of forest land converted to non-forest uses from 2007-2012 and 2012-2015. The number of acres developed during these two time periods were averaged together (average = 4,051 acres) and implemented in our modeling effort as the average forested acres lost to development each year in New Jersey. We recognize that this data is likely not representative of present-day land conversion/development in the state, but it is the most recent and localized data available. We also recognize that by averaging the two development rates together and applying the result to each year from 2023 to 2050, we are implying that the rate of development is linear over time, which is not realistic. We included a second development projection where we increased development by 2,000 acres per year (conversion of 6,051 ac of forest to non-forest uses) to capture potential increases in development since 2015.  

In this scenario, we only applied forest conversion/development to privately owned forested acres (918,447 acres), as approximately 50% of New Jersey’s forested lands are owned by the state, local, and federal governments and are unlikely to be developed into the future. Privately owned forested acres are the most likely to be sold for development.  

### Within FVS 
FVS was not used for the forest management portion of this scenario. We only utilized the existing “Lab Conditions” coefficients for this scenario and assumed an entire loss of forested acreage as a result of forest development into the future. We aren't managing land in this scenario, so there are no additional forest management-based carbon coefficients to go with the lab conditions carbon coefficients.

### Output Methodology 
Since we applied this scenario to private forest lands, we proportioned the number of developed acres per year by forest type group so we would know how many acres to "develop" in each forest type group in each year. We excluded more wetlands-centric forest type groups (oak/gum/cypress & elm/ash/cottonwood) from this scenario as wetlands are unlikely to be developed. Once we figured out how many acres would be developed each year, we multiplied the "lab conditions" carbon coefficients by the acres developed (from one reporting year to the next) to figure out how much carbon we would lose for the next reporting year. We then subtracted the developed acres from the total acres and multiplied the result by the "lab conditions" carbon coefficient to figure out how much carbon there was in undeveloped forests in that reporting year. To get net carbon we subtracted carbon lost due to development from total carbon. We repeated this for each reporting year, making sure to adjust the number of developed acres based on how many years have passed between reporting cycles. We ran two different development scenarios where forests were converted to non-forest uses at 4,051 ac/yr and 6,051 ac/yr.  

### Calculation (For each reporting year) 

Net Carbon = ((ClabF1 *( ATF1 - ApriF1 )) – (ApriF1*ClabF1)) + ((ClabF2 *( ATF2 - ApriF2 )) – (ApriF2*ClabF2)) + ((ClabF3 *( ATF3 - ApriF3 )) – (ApriF3*ClabF3)) … + ((ClabFN *( ATFN - ApriFN )) – (ApriFN*ClabFN))

Where:
ClabFn = Lab Conditions carbon coefficient for forest type n

ATFn = Total Acres for forest type n

ApriFn = Private Acres for forest type n

N = total # of Forest type groups

### Yield Curves
![Develop](https://github.com/New-Jersey-Forest-Service/ForCARMA/assets/101826099/1d3673a0-7570-4866-88c9-5fa8302791a6)

*As of 4/12/24 this is a new set of yield curves! We realized a major error in our previous version (it was not taking forest growth into account), and have corrected it. 


## Private Lands Stewardship Program
For this scenario, we looked specifically at privately owned acres that are enrolled in our NJFS Forest Stewardship and/or Farmland Assessment Programs. “Non-appurtenant woodland” is acreage composed of woodland which qualified for Farmland Assessment by meeting all statutory requirements with respect to income, acreage, years actively devoted to agricultural use, and compliance with an approved woodlot management plan.  We utilized non-appurtenant acres within privately owned forests in our programs for this run as these acres are the most likely to have forest management occurring. 
When private lands’ forest management data is compared to the “lab conditions” scenario, there is no significant difference in net carbon (not statistically tested, just visually on the graph). An assumption made in this scenario is the harvesting on all private lands of .06 cords/acre/year or 6 cubic feet of wood (one cord is equal to 128 cubic feet, measured as a pile 8 feet long, 4 feet high and 4 feet wide, to exclude air space we assumed 90 cubic feet per cord).  We acknowledge that harvesting .06 cords of wood per acre per year is not implemented on every privately owned forested acre and is definitely not the only type of forest management being implemented on private forest lands in New Jersey. However, until further information is incorporated, this will be the first attempt at incorporating a private lands forest management scenario. 

### Within FVS  
We implemented a thinning throughout a diameter at breast height (DBH) range by a specific volume per acre per year for the forest management prescription. The DBH range was 12-20 inches (the size of trees most commonly cut on private lands according to NJFS Private Lands staff and analysis of Forest Stewardship Plans/Woodland Management Plans) across all tree species. A minimum harvest level of 6 cubic feet per acre per year was therefore prescribed and modeled.

### FVS Output Methodology 
Carbon coefficients were applied to all acres across forest type groups covering 1,974,102 forested acres, 263,620 of which are non-appurtenant acres. This forest management scenario is based on data from our Private Lands Forest Stewardship and Farmland Assessment Programs, where we can see that private landowners harvest an average of .06 cords of wood per acre per year. In order to calculate net carbon, we first multiplied the private lands forest management carbon coefficient in a given year and forest type group by the amount of non-appurtenant acres in that specific forest type group. Next, we subtracted the non-appurtenant acres for the same given forest type group from the total acres for that forest type group to get total un-managed acres, and then multiplied the lab conditions carbon coefficient for that same given year and forest type group by the un-managed acres. Finally, we added together the total private lands carbon and the non-managed lands carbon to get net carbon for that year/forest type group. We repeated these steps for each forest type group and each reporting year (2023, 2028, 2030, 2033, 2038, 2043, 2048, 2050).  We added up net carbon for all relevant forest type groups for each reporting year to be able to graph carbon over time.

### Calculation 
Net Carbon = ((CpriF1 * AnonaF1) + (ClabF1 *( ATF1 - AnonaF1))) + ((CpriF2 * AnonaF2) + (ClabF2 *( ATF2 - AnonaF2))) + ((CpriF3 * AnonaF3) + (ClabF3 *( ATF3 - AnonaF3))) … + ((CpriF1 * AnonaF1) + (ClabF1 *( ATF1 - AnonaF1)))

Where:

CpriFn = private lands carbon coefficient for forest type n

AnonaFn = non-appurtenant acres for forest type n

ClabFn = Lab Conditions carbon coefficient for forest type n

ATFn = Total Acres for forest type n

N = total # of Forest type groups

### Yield Curves
![LabConditions PL](https://github.com/New-Jersey-Forest-Service/ForCARMA/assets/101826099/e98568ec-6e8f-40a9-ac55-6c5c581fed4c)
![PrivateLands](https://github.com/New-Jersey-Forest-Service/ForCARMA/assets/101826099/745ee1fd-0e98-4ce0-bae5-27d06f7b8f6f)





