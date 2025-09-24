


**1.	General description**


The Land module is one of the eight modules belonging to the WILIAM model. A complete description of this module is found in Mediavilla et. al. 2025. 
It is structured according to several submodules as shown in the Figure 1, which reflects, as well, the relationships of Land module with the rest of the WILIAM model. The Land module is working in 9 global regions (EU27, UK, CHINA, EASOC, INDIA, LATAM, RUSSIA, USMCA, and LROW).


![F1](https://github.com/user-attachments/assets/52b7052e-6e4c-4255-99d1-e32a4b82c47c)

Figure 1: Main features and relations of Land module with the rest of the WILIAM model.


The interactions between the Land module and the rest of WILIAM model are (see Figure 1):

•	With the Economy module: receive the Gross Domestic Product per capita (GDPpc) to calculate the demand for land products for food. It also receives the production of the sectors (output real) to calculate the demand for wood for industry.

•	With the Society and Demography modules: takes the value of the population to calculate the  demand of food and land for urbanization and provides the variable availability of food that is used to calculate nutritional indicators.

•	With the Energy module: takes the demand of bio energy (from crops and forestry products) and the land demanded for solar energy.  Land gives to the Energy module two feedback signals of availability of bioenergy and land for solar. 

•	With the Climate module: gives the emissions derived from land use changes, forest use, methane from livestock and fertilizers and gives the impacts of climate change on crop yields and sea level rise.



**2.	Features and policies**


The Land module incorporates a wide range of features which  are shown in Table 1.


![T1](https://github.com/user-attachments/assets/8f64cddf-a8f0-4023-8cfd-49ea1fb91f23)

Table 1: main features and policies of the Land module of WILIAM



**3.	Description of Submodules**


The Land module is structured into several submodules that are described in the following sections.


**3.1 Land Uses submodule**


The Land Uses submodule calculates the available land by region by allocating it among 12 uses categories. These categories are primarily based on FAO's land uses classification with additions from land cover FAO categories to ensure completeness. 
Figure 2 shows a diagram of the main variables calculated in this submodule. Land use changes are driven by the continuation of observed past trends and from the following factors:

•	Urban expansion (driven by population growth)

•	Solar energy (driven by the demand for solar electricity)

•	Cropland loss due to sea level rise

•	Reforestation and forest plantations (driven by policies) 

•	New cropland (driven by the global shortage of crops)

The Land Uses submodule is fundamentally based on the maintenance of trends of land evolution coupled with policies of demand and land protection. The allocation between the demands of different uses occurs within a dynamic of “all against all” competition in which priorities may be established. 



![F2](https://github.com/user-attachments/assets/f45a2ee6-f92f-48a1-8e98-57504e76456e)

Figure 2. Land uses submodule: information flows. 



**3.2	Crops and Yields submodule**

The Crops and Yields submodule manages the agricultural production (see Figures 3 and 4). Once the Land Uses submodule has calculated the area of cropland, the Crops and Yields submodule calculates the percentage of cropland dedicated to each crop. It is driven by the relative shortage of each crop and reallocates land   to those crops with the highest shortage, thereby, equilibrating demand and supply. 
The agricultural production is calculated by multiplying the area dedicated to each crop by the yields. Mixed or separated yields can be chosen for irrigated and rainfed crops, the selector SWITCH SEPARATE IRRIGATED RAINFED enables to choose between these options (in present version of the model only combined yields are operational).



![F3](https://github.com/user-attachments/assets/b57ccb62-3853-43f5-9935-f54d8d1ad854)

Figure 3: Crops  submodule: flows of information.



WILIAM Land module considers various types of agricultural management. Developed regions are almost 100% based on high input industrial techniques, while developing nations still have significant shares of low inputs traditional agriculture. The rising price of fertilizers due to scarcity of natural gas and oil might also force farmers to produce with low inputs. The transition to regenerative ecological management might also be driven by policies adopted by governments. All these possibilities have been included by considering five types of agricultural management: 

•	Industrial: high input agriculture. 
•	Traditional: low input agricultural techniques based on extensive use of manual labor. 
•	Low input:  low input agriculture that would result from the eventual lack of fertilizers.
•	Regenerative: agriculture that uses advanced ecological techniques.
•	In transition: agriculture that has started the transition to regenerative practices but has not completed it.

The impact of climate change on crop yields is incorporated endogenously, drawing on the work published by Waldhoff et al.  
and data on GHG concentrations from the WILIAM Climate module. Soil degradation on yields is also considered in a stylized way, according to FAO 2021 and Mutopo et al. 2011.  	
Two essential policies are applied in the Crops and Yields submodule: the change from tradition to industrialized agriculture and the transition to agroecological management. The eventual effect of oil and gas prices on agriculture, at present, is introduced as a policy since the endogenous relation with oil and gas prices   has not been established yet. Data on the historical share of agriculture and relative yields of each crop and region under traditional and low input  regime have been taken from the Map Spam database (MapSpam 2024).  



![F4](https://github.com/user-attachments/assets/a0099039-ad58-4628-830c-e5cf66b4a3d4)

Figure 4. Yields submodule: flows of information. 



**3.3 Grasslands submodule**

The grasslands submodule calculates the absorption of carbon in pastures’ soils. It incorporates the possibility of a gradual change to five types of pasture management: severely degraded, moderately degraded, improved grassland with medium and high input and regenerative grazing ( agroecological management Bai et. al. 2022 and Virgilio et. al. 2019). 
  This enables test some options of nature-based carbon dioxide removal, which, according to IPCC 2022   are only recently being implemented in IAMS.  The flows of information are shown in Figure  5. 



![F5](https://github.com/user-attachments/assets/9ac8638b-e1ea-408b-9e6d-8b19a5abb985)

Figure 5. Grasslands submodule: flows of information. 



**3.4	Forests submodule**

The Forests submodule (see Figure 6) is based on a model of forest biomass balance that includes biomass growth, forest area changes, natural disturbances and extraction of forestry products for human use. It is an improved version of  the model by Zhang et al. 2021 , adding the natural disturbance and the maximum biomass potentials calculated by Roebroek et al. 2023 .  This comprehensive approach considers the possibility of forest degradation due the extraction of biomass for energy and other uses, even though the forest area might not be reduced.

Forest submodule includes the distribution of the demand for forestry products among regions (differentiating energy and industrial uses) and a policy of self-sufficiency, that drives regions to depend less on imports to fulfil their wood demand. A policy of limits on forest extraction enables the halting of wood logging when the stock of biomass falls below a desired threshold. This policy restricts the biomass available for energy, consequently reducing the potential energy available to the Energy module.
 
The stock of forest biomass is used to calculate the carbon stock, both above and below ground, as well as  the forests net CO2 flows, using the values from Demand   Penman et al. 2003   and Machado et al.



![F6](https://github.com/user-attachments/assets/a2a95a99-84fd-4109-88b8-1ba1798bf263)

Figure 6. Forests submodule: information flows. 



**3.5	Diets and Land Products Demand submodule**

The Diets and Land Products Demand submodule, as shown in Figure 7, computes the demand for a range of land products (crops and forestry products) required for food, energy, and industrial purposes. 
The crops demanded for food are calculated based on diets driven by GDP, and are calculated for 9 regions and 14 food categories using the historical patterns of food consumption versus GDP per capita extrapolating or interpolating them. A policy of diet change is added to this GDP-driven diet. The options for the diet policy include a flexitarian diet, a 50% plant based diet a 100% plant-based diet  and a custum diet designed by the user.

The fish is subtracted to calculate the demand for food that comes directly from croplands (fish intake is considered to be unlimited at present version of the model). Finally, the crops demanded for food are determined by multiplying by an Agro-food transformation matrix, which relates food items to land products.

The crops required for biofuels and the wood required for energy are obtained from the Energy module and transformed from energy to land products using the data of the average products used for bioenergy in past years. The wood demanded for industry is proportional to the economic activity of the industries that are more intensive on the use of wood (Wood Manufacture and Construction). The average intensity of wood for industry is calculated using  historical values of wood consumption divided by the economic output of those two sectors (source WIOD, Timmer et al. 2015 ).  

The land products demand, calculated in this submodule, is confronted with the land products available, as estimated in Crops and Yields and Forest submodules, and distributed to regions and uses in the Land Products Availability submodule.

If the demand for food exceeds production, a shortage signal appears. This signal is used to calculate the diet available, the one that would be considered realistic according to physical and policy limitations. 
The demand for forestry products is also confronted with the. If the demand cannot be met, a signal is sent to Energy module to reduce the consumption of energy from forestry products. 



![F7](https://github.com/user-attachments/assets/64473397-69f0-4bf8-afaf-ce8373693260)

Figure 7.  Diets and Land Products Demand submodule: information flows. 



**3.6	Land Products Availability submodule**

In the Land Products Availability submodule (see Figure 8), the supply and demand of land products are compared. The supply (land products available) is distributed first among regions and then among uses and, finally, compared with the demand to estimate their shortage/surplus. The distribution among regions considers the fact that, even when the production is not transported, most of it is subject to international prices, and the market is similar to a pool where all regions offer products and all regions demand. There is, nevertheless, a percentage of the production due to very small land holders that is not subject to these markets and is also considered. 

This pool distribution is modelled using the allocate by priority function in VENSIM and is based on the demand of each region calculated in the Diets and Land Products Demand submodule. Note that this distribution is not a proper model of the international trade but a simplified distribution centered on the relations between production and the final consumption of people. 
The global availability of crops (which is a signal that compares global crops production and demand) is fed back to the Croplands and Yields submodule to regulate the amount of land dedicated to each crop and to the Land Uses submodule to regulate the land allocated to croplands. The availability of land products for food is sent to the Diets and Land Products Demand submodule to estimate the diet available and the land products available for energy go back to the Energy module to limit the amount of bioenergy consumed. 



![F8](https://github.com/user-attachments/assets/34b14c17-685d-4e50-80e7-cd72faff9ac7)

Figure 8. Land Products Availability submodule: flows of information. 



**3.7	Emissions submodule**

The Emissions submodule (Figure 9) dynamically calculates the following land-related GHG emissions:

•	Agriculture, Forestry and Other Land Use (AFOLU) GHG emissions related to land use, 

•	Emissions related to land use changes and forestry activities (LULUCF), 

•	Agriculture emissions: fertilizers, rice cultivation and livestock (ruminants)

CO2, CH4, and N2O emissions are endogenously calculated following the IPCC guidelines  (Eggleson et al. 2006).  The equations vary by land use, and consider the specificities of regional climate, vegetation, and soil conditions in each of the regions.
LULUCF emissions are calculated based on the land use changes calculated in Land Uses submodule. In the case of those land use changes that imply carbon uptake (such as carbon stock increase, for example from grassland to forest), the time needed to reach the equilibrium in the   new state, is considered. 

The change in soil carbon due to different types of agricultural management is also calculated based on the information from the Crops and Yields submodule. 



![F9](https://github.com/user-attachments/assets/a6e11ac5-d3cf-4176-a401-3216c25209db)

Figure 9.  Emissions submodule: information flows. 







 

