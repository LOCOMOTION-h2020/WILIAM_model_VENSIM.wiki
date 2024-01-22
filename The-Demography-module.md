# General description

The economy is conditioned by humans, including their consumption. Food, energy, extraction of resources and their use are derived from the composition, size location and characteristics of the population. The population also produces the workforce for the economy, therefore an improved understanding and endogenization of age of population enables modelling of labour. This section briefly explains the physical dimension, i.e., mathematical equations representing the sex (female, male) and age of humans (5-year cohorts until 80) by region (35), including annual migration flows, fertility and mortality. A conceptual scheme of the Demography module is shown in the Figure. 

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/ac775aae-6e16-48b5-8921-02d3551ea386)

Figure.  General scheme of the Demography module in WILIAM.

Endogenous variables in the population dynamics are births, deaths, and migration flows, expanded to the life expectancy at birth and mortality rates. Exogenous data feed the model with historical data, which is also used to implement realistic scenario hypothesis for the future trends. These are:

* According to the literature, women are the drivers of reproduction, being those affected by both fertility rates and gender ratio to estimate new people in the model. 
* An exercise of endogenization has been the calculation of mortality rates (by sex, age cohort and region) as of life expectancy at birth (by sex and region) through exponential equations, i.e., one by age cohort. The analytic equations are reproduced in the model with the same parameters, constant assumptions.
* Migration flows are complex and there is not a comprehensive method in the literature to represent the causes and effects on demographic changes. Consequently, the model applies exogenous assumptions as constant values that can be modified in case the user would like to test specific scenarios. Emigration rates get the number of people that leave from each region, then shares of emigration allocate such quantities across the rest of the regions with net balance equal zero.
* Some relationships have been considered from the literature about climate change impacts in relation to the loss/improvement in health, represented by the life expectancy at birth. The parameters of those relationships are exogenously assumed as constant hypothesis.
* Switches are a common feature the user may activate or not specific parts of the system. Specifically, there are two switches in the Demography module, one to facilitate the omission of migration flows and the other to activate the feedbacks to the life expectancy at birth.
  
Interactions with other modules go in both directions:

* Climate (GHG emissions), economy (annual government expenditure on health), and the average schooling time (education) have influence in the life expectancy at birth.
* Population clearly affects the evolution of household’s composition which, in turn, it has influence on consumption throughout demand functions in the economy.
* Also, in the economy, people available for the labour market come from the demography.

The demand of food is determined by diets, an approach presented in the chapter dedicated to the Land and Water module (Section 4.7). It is highlighted here that the nutritional assessment does not include feedback to demographic variables since there is not agreement in literature to do it at the level of aggregation of WILIAM. 

# Methodological approach

# Data sources
All the data used in this module has been gathered from the United Nations database (United Nations, 2023).

# Implemented policies
The Demography module is useful to observe future trends of population distribution and size. A user can customize and apply three predefined policies:

* Fertility rates: this policy target defines the fertility rates for the future in regions by 2050. Values are based on the historical period (2005-2020). SELECTION: low fertility rates (1, left box in sheet "demography_data"), average (2, box in the middle in sheet "demography_data"), or high (3, right box in sheet "demography_data").
* Life expectancy at birth: this policy target defines the life expectancy at birth for the future in regions. Values are based on the historical period (2005-2020). SELECTION: minimum LEAB (1), average (2), or maximum (3). In the model there is a SWITCH (SWITCH DEM LIFE EXPECTANCY AT BIRTH) to choose between (0) exogenous pathway and (1) endogenous feedbacks for life expectancy at birth.
* Migrations: this policy target activates (1) or deactivate (0) the existence of international bilateral migration flows for the future. Default included data from (Abel & Cohen, 2022), but they may be changed.

# key outputs
The main outputs of the Demography module are:
* Births and deaths.
* Net emigration flows by region.
* Stock of population and derived aggregations

# References
