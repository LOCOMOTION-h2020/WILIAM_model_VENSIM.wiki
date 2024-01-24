# General description
The core of the Economy module of WILIAM is an input-output (IO) model that has been extended by endogenous final demand (as in a type ii IO model) and by mutual feedbacks between quantities and prices (as in a Computable General Equilibrium (CGE) model) (see Figure). In contrast to CGE models, the IO model in WILIAM has New Keynesian features, as markets are not generally cleared by the price mechanism, but effective demand under supply constraints determines the outcome for the different industries. The macroeconomic IO model in WILIAM is especially designed for incorporating feedbacks between the economy and nature. That comprises primary energy supply, land use and water supply as well as the feedbacks of climate change to the economy. 

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/4b768159-a260-4a19-9298-f1ca8ec56eca)

Figure: Main components and relations of the economy module.

# Submodules
The Economy module of WILIAM encompasses eight submodules: households, government, firms/production, energy and materials, investment/capital, labour, international trade and prices.

The Households submodule of WILIAM covers multiple household types that consume and react asymmetrically depending on their economic circumstances and preferences over time. The submodule is inspired on the architecture of the consumption block of the FIDELIO model (Kratena et al., 2017) and create a structure of demand equations in which 13 different bundles of goods are distinguished. Households consume according to their preferences, out of disposable income and out of their real assets and financial situation.

On the other hand, it is well known that IAMs have been widely used to assess technology-based solutions to curb global warming, but moving people’s lifestyles towards climate-friendly behaviour could have an enormous potential as well  (van de Ven et al., 2018). Given the relevance of behavioural change in climate change mitigation, some alternatives for its modelling have been developed in WILIAM. 

The Government submodule comprises the main interactions among households, firms and the General Government, which encompasses Central Government, State Government, Local Government and Social Security Funds. The core of the module is based on the System of National Accounts  (United Nations, 2010) (*1) and covers the different components of the government revenue, expenditure and balance (deficit/surplus). The different components of the government accounts are linked to other parts of the economic model through a number of equations describing the relations between the different agents of the economy. The architecture of this submodule is inspired in the government module of the FIDELIO model (Kratena et al., 2017), but it has been modified in several directions. First, it has been adapted to operate in a System Dynamics framework by introducing lagged variables and modifying the mechanism of adjustment of revenue-expenditure-deficit, in order to eliminate the simultaneity of some equations. Second, the model has been enriched by including a better description of the government final consumption expenditure and gross fixed capital formation following the Classification of the Functions of Government (COFOG). Third, tax rates on income and wealth have been modelled in order to capture the progressivity of fiscal systems. Finally, the model has been linked to and is consistent with the Government Financial Accounts.

The Production submodule is Dynamic Econometric Multi-regional IO model. The IO model employed in WILIAM belongs to the class of Keynesian macroeconomic IO models, where behaviour of the economic agents (e.g., industries, households) is based on econometric estimations which are derived mainly from New-Keynesian economic theories with some elements of traditional neoclassical microeconomics (substitution in trade, consumer demand systems). The multi-regional input-output (MRIO) framework is also used for the price IO model, where each region chooses shares of imports in total expenditure (for intermediate and final users) for given composite good prices. The latter is a function of all regional output prices. Among the new features of the production block are the specification of the gross fixed capital formation and the dynamics of capital stock; the new price submodel; the new submodule of international trade; the new labour submodule; the integration with the bottom-up Land and Water, Energy and Materials modules; or the integration of climate change impacts and adaptation. The number of regions and industries represented in the model has also been expanded, and special attention has been paid to the representation of those industries more relevant for the analysis of decarbonisation pathways such as primary industries, energy sector or transportation. The latter has been specifically conceived to ensure a better connexion with several modules of the WILIAM, especially the land, the materials and the energy modules. The link between the Economy, Energy and Materials modules of WILIAM has been reinforced in WILIAM increasing the consistency of the model and introducing dynamism in the IO structure.

The International trade submodule describes the substitution potential in trade flows, triggered by factors that determine substitution between imported and domestic products on the one hand and between different sources of origin of imported products on the other hand. The MRIO framework in WILIAM comprises trade flows information at the detailed level of users, i. e. of industries and final users (private and public consumption, investment) for each receiving region (by sending region and user). Trade elasticities are introduced into this framework via flexible expenditure shares of each user for each good from any region. Substitution in trade via Armington or gravity equations is introduced at two different nests for every industry and final private consumption: (i) domestic/imported, and (ii) imports by origin. The former interacts with regional IO coefficients of the MRIO system. The general technology in terms of total IO coefficients is given for the International trade submodule. This is determined in other parts of the model, mainly by structural change within industries (electricity sector) and by the productivity of aggregate inputs (labour, energy and intermediates). For any given set of total IO coefficients of a region, the regional coefficients of the MRIO system change with trade substitution. This is the main characteristic of trade substitution in the MRIO framework, namely the feedback on regional output patterns. 

The Labour market submodule of WILIAM is not specified as fully competitive like in CGE models with full employment, where the price of labour balances supply and demand. Unemployment in these models can only be voluntary and is caused by reactions of the labour supply to the wage rate or by the distortion of the price of labour due to payroll taxation. In these models, the price of labour exerts an influence both on the supply and the demand of labour. The latter is usually described by a labour demand function derived from a production or cost function (in most cases CES). The supply of labour reacts with a certain elasticity to the wage rate without - in most cases - differentiating between the intensive (hours) and the extensive (persons) margin. 

In WILIAM, the price mechanism is not trimmed to balance all markets towards a general equilibrium. Though, it incorporates a price feedback from the labour market (wage bargaining) affecting the supply curve via a price mechanism. The price equation also includes an adjustment mechanism that ensures that demand does not exceed maximum production capacity. Beside these feedbacks, sectoral outputs are in principle demand driven. In contrast to CGE models, WILIAM is motivated by a short to medium-run perspective and thus explicitly capture the transition between the past and the future (non-equilibrium states), whereas CGE models compare two different full equilibrium states, i.e., before and after a system intervention takes place (long-run perspective).

The regional output price equation is formulated as a mark-up on variable costs, i.e., unit costs of intermediates and labour unit costs. The mark-up, therefore, covers the capital cost term as well as a mark-up in the narrow sense due to imperfect markets. It is specified as a function of the industry output gap and therefore will take into account the positive impact of capacity utilisation on the rate of return on capital as well as inflation expectations that depend on the output gap for a given monetary policy.   

*1 - The website of [EUROSTAT](https://ec.europa.eu/eurostat/statistics-explained/index.php/National_accounts_-_an_overview) offers an overview of the National Accounts.

# Methodological approach
This section describes the equations of the different submodules of the economic module. The main elements of the equations include endogenous variables, exogenous parameters (denoted by the prefix EXO_) and econometric parameters (denoted by the prefix Constant_, Alpha_, Beta_, Gamma, …). All variables are expressed in nominal terms expect those with the suffix _real, which indicates that the variable is expressed in 2015 constant prices. The suffixes _BP and _PP indicates that the variables are expressed in basic and purchaser prices respectively. Additionally, the following sub-scripts are used: 

* q,r,s: denote regions.
* t: denotes year.
* u: represents all the industries (i) and final demand components (c).
* i,j: represent all the 62 industries in the WILIAM IO framework. We can distinguish four types of industries :
  * k: non-energy industries
  * Energy industries :
    * f: industries selling final energy to industries and households (i.e., mining of coal and lignite, extraction of peat; petroleum refinery; transmission, distribution and trade of electricity; manufacture of gas, distribution of gaseous fuels through mains and steam and hot water supply).
    * q: industries transforming energy inputs into final energy (i.e., petroleum refinery; production of electricity by coal; production of electricity by gas; production of electricity by nuclear; production of electricity by hydro; production of electricity by wind; production of electricity by petroleum and other oil derivatives; production of electricity by solar photovoltaic; production of electricity by solar thermal; production of electricity n.e.c., including production of electricity by biomass and waste, production of electricity by tide, wave, ocean and production of electricity by geothermal; manufacture of gas, distribution of gaseous fuels through mains and steam and hot water supply).
    * e: energy-extracting industries and industries supplying energy for transformation (i.e., mining of coal and lignite; extraction of peat; extraction of crude petroleum and services related to crude oil extraction, excluding surveying; extraction of natural gas and services related to natural gas extraction, excluding surveying; extraction, liquefaction, and regasification of other petroleum and gaseous materials; mining of uranium and thorium ores; petroleum refinery; manufacture of gas, distribution of gaseous fuels through mains and steam and hot water supply).
* c: represents the components of the final (c): household consumption, consumptions of Non-profit institutions serving household, government consumption, gross fixed capital formation, change in inventories and valuables.
* l: represents the 13 household consumption categories.

## The household submodule

In MEDEAS, households’ demand depended exclusively on their main source of income, wages (Capellán-Pérez et al., 2020). Nevertheless, other income sources or even wealth portfolios may affect households’ total final consumption expenditure. This issue can only be analysed in an approach that incorporates household heterogeneity, either by explicitly dealing with different household types or – if the data do not allow it – by a specification that implicitly considers household heterogeneity. 

In the macroeconomic literature of the last decades, the most important aspect of household heterogeneity refers to the consumption reaction to transitory income changes. These differences in consumption propensities with respect to income and net assets explain differences in fiscal multipliers. In disaggregated models with input-output cores – either CGE or Macro-Econometric (ME) models – the heterogeneity of households implies that different income-to-consumption reactions plus socio-demographic characteristics like age can have an impact on the economic structure and the aggregate economic outcomes (Kim et al., 2013). Macroeconomic models have introduced different household types in terms of their reaction in consumption to transitory income shocks. That led to the distinction between “Current Income” (CI) and “Permanent Income Hypothesis” (PIH) households as – for example – in (Campbell & Mankiw, 1991) and (Auerbach & Gorodnichenko, 2012) or to the distinction between “savers” and “borrowers” as in (Eggertsson & Krugman, 2012). One line of research that explains empirical deviations from the PIH is the “buffer stock model” (C. D. Carroll, 1996; José Luengo-Prado, 2006). This strain of the literature emphasises income uncertainty and down payments for durables as specific savings motives that explain deviations in consumption behaviour from the pure PIH model. In addition, previous literature notes that total resources of households – “cash on hand” –  are the major driver of households’ consumption in both micro- and macro-economic applications (Jappelli & Pistaferri, 2014; Kratena et al., 2017). The concept of cash on hand generally measures total household resources as the sum of disposable income, net financial assets and housing stock. For modelling households in WILIAM we follow a similar philosophy.

There are two blocks of equations in the household submodule. On the one hand, resource equations determine households’ disposable resources according to their economic situation. On the other hand, demand equations determine how much households spend on different goods and services depending on their resources and preferences. Households are modelled in all regions of WILIAM i.e., the EU-27 countries plus eight non-EU regions. Nevertheless, our approach distinguishes two different casuistries according to the number of household types (H) considered in each region. While the two approaches differ in the number of households considered, they are modelled using the same equations (both in structure and components), which ensures comparability of results across regions. In the following, we explain the main differences between the two approaches:

**Household heterogeneity in a multiple households approach (H>1).**

In these regions, households are explicitly modelled from a heterogeneous perspective, i.e., the number of household types considered is larger than one. In general, a total of 60 household typologies are modelled, representing the population by groups of interest, i.e., by urban/rural location, household composition and income level. Such a heterogeneity enables the model to capture macroeconomic (Fisher et al., 2020; Krueger et al., 2016), distributional (Böhringer et al., 2019) and environmental (Sommer & Kratena, 2017) asymmetry of effects, stemming from the existence of different propensities to consume across household typologies and countries (C. Carroll & Kimball, 1995; Jappelli & Pistaferri, 2014, 2020)). Moreover, in these regions, we account for changes in the weights of different types of households over time, which makes it possible to analyse, for example, the effects of changes in demographic composition (e.g., urbanisation), socio-economic shocks (e.g., increasing income inequality) or shifts towards climate-friendly behaviour (e.g., more households with environmentally sustainable consumption habits).

**Household heterogeneity in a single household approach (H=1).**

Unlike the previous approach, for these regions the modelling of households is less sophisticated and is based on a homogeneous approach, i.e., households are represented by a single representative household (the average household in society). For these cases, therefore, heterogeneous effects among households are not distinguished directly, but can be taken into account by assuming that only one share of total households reacts like CI households (Campbell & Mankiw, 1991)  by taking that into account in the aggregate consumption function, as laid down in (Sarantis & Stewart, 2003). These demand equations reflect the average reactions of consumers to shifts in their economic situation and preferences.
In what follows, we describe the equations through which households make their consumption decisions, depending not only on disposable income but also on their economic stability reflected in terms of wealth (buffered by indebtedness) or the evolution of products’ prices. 

### Household income and wealth
Households receive primary incomes from different sources that, once redistributed, determine their disposable resources either for consumption or saving. Thus, households’ disposable income (Disposable_income_rht) of a generic household h (with h=1,…,H) from region r (with r=1,…,R) in a given year t (with t=1,…,T) is defined through the following accounting identity:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/d26b951c-b2ba-4b34-8994-b129c782b560)

where,
* Number_HH_rht is the number of housholds by type and region.
* Share_Labour_income_rhit, Share_Capital_income_rhit, Share_Social_benefits_rht are the share of Labour income (〖Labour_compensation〗_rit), operating surplus (Gross_Operating_surplus_rit), and social benefits (Social_benefits_rt) received by each household.
* Exo_rate_Social_security_rit is the rate of social contributions.
* Exo_Tax_rate_Operating_Surplus_rit, Exo_Tax_rate_Income_rht, and Exo_Tax_rate_Wealth_rht. are the taxz rates on the operating surplus, household income and wealth respectively.
* Exo_HH_Assets_yield_rht is the yield of the assets owned by each household (HH_Assets_rht)
* HH_Income_rht is the gross income by household and is calculated as:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/60e0211c-69f6-4af4-8c45-1d2da4bd4432)

where, 
* Net_wealth_rht is the net wealth by households computed in the financial module
* Exo_Other_transfers_rht are other transfers received by households.

### Household consumption
On the consumption side, one of WILIAM’s priorities is to model the heterogeneity of the propensity to consume of different types of households in different macroeconomic environments, depending on their preferences and available resources (disposable income and net wealth). Accordingly, the equations presented below aim at capturing – as much as possible – how such a heterogeneity across households affects the demand for goods. We deal with different dimensions of heterogeneity, as consumption is undertaken by several types of households, on the one hand, and split up into distinct categories and goods, on the other hand. This is accomplished by means of multiple interlinked equations that take into account the heterogeneous effects across households in different regions and, at the same time, also allow us to determine both total consumption and its distribution across goods (see Figure below).

At the top level of Figure, we have a distinction between durable and non-durable goods. According to (Sarantis & Stewart, 2003), we can expect a relatively stable proportion of durable to non-durable expenditure in the mid-term. Therefore, total household consumption expenditure (Consumption_total_hrt) can be obtained as the sum of durable (Consumption_durable_hrt) and non-durable (Consumption_non_durable_hrt) consumption expenditure:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/8aeda7b3-db64-4cee-9237-e5fe9cf07e53)

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/168f7820-8ba6-4af6-bae7-6b6b7d3b27f0)

Figure: Overview of household consumption in WILIAM.

#### Consumption of durables
There are three types of durable goods: housing services (Consumption_Housing_services_rht), appliances (Consumption_Appliances_rht) and vehicles (Consumption_Vehicles_rht), so that the consumption of durables is determined as follows:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/21e75027-d90c-4f03-b7cb-72ee09c38aab)

The consumption of each of the components of durable consumption is calculated by multiplying their respective propensities to consume times the disposable income: 

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/478ce8b3-dbf8-484a-8b67-4d90db319d5b)

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/5801a1de-6585-4e79-8e23-749c11388748)

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/10dba01b-3f90-4bdc-b66c-5d5f04f4edae)

Housing services include actual and imputed rents, as well as other costs for the maintenance and use of the dwelling. In this regard, it is worth clarifying why imputed rents are included as part of households’ consumption expenditure to avoid misinterpretation. National Accounts treat the rental value of the tenant-occupied housing and the imputed rental value of owner-occupied housing as an expenditure. This implies accounting for a hypothetical rent that owners would have paid if they were renting their housing to themselves. The underlying reason for that is to ensure comparability of macroeconomic measures over time and across countries with no distortions associated with fluctuating rental market activity. Moreover, housing services must be distinguished from investment in housing, considered gross fixed capital formation instead of consumption. Keeping these insights in mind, households’ propensity to consume of housing services is obtained as follows:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/4c81fb1d-0856-44fc-bc4f-7cf1a50aeaaf)

where Constant_Housing_services_rh, Beta_Housing_services_1_rh, Beta_Housing_services_2_rh and Delta_buffer_rh are region- and household type-specific parameters. This specification is similar to that of appliances and vehicles. The first three are derived from econometric estimates and have the following interpretations: Constant_Housing_services_rh is a constant that captures different region and household type effects; Beta_Housing_services_1_rh is the income elasticity and Beta_Housing_services_2_rh stand for the wealth effect on expenditure (i.e., the effect whereby households’ consumption grows as the value of their assets – both dwelling and financial portfolios – increase). Wealth accumulation generates confidence in households about their present and future economic stability encouraging consumption, but this effect is softened by indebtedness. Hence, the parameter Delta_buffer_rht=(Housing_stock_rht+Financial_assets_stock_rht)/(Housing_stock_rht+Financial_assets_stock_rht - Loans_stock_rht) serves as a buffer to the wealth effect as households’ debts increase in relation to their assets. 

#### Consumption of non-durables
The consumption of non-durables (i.e., all those items excluded from the durable equations presented above) is determined as follows:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/aec6fbfd-95ad-48ce-ae1c-358c5da175a9)

As shown in the previous Figure, non-durables are split up between energy and non-energy commodities. On the one hand, energy goods are modelled in a very detailed way by incorporating specific equations for different energy demands and connecting them with the energy module.
For all transport related expenditures, i.e., the sum of fuel expenditure for private transport (Consumption_Private_transport_rht) and expenditure in public transport (Consumption_Public_transport_rht), consumption expenditure is derived in three steps. First, total demand for transportation in million passenger-kilometres (pkm) (Total_PassengerKm_hrt) is obtained from the following equation:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/5d8f54b8-799d-45b4-ae76-dfda8f89f7fb)

where Constant_Total_PassengerKm_rh, Beta_Total_PassengerKm_1_rh,  Beta_Total_PassengerKm_2_rh are region and household type-specific parameters obtained from econometric estimates that have the following interpretations: Constant_Total_PassengerKm_rh is a constant that captures different region and household type effects; Beta_Total_PassengerKm_1_rh,  measures the elasticity of total pkm with respect to total expenditure on non-durables, being Price_Non_Durable_rht a price index for these products; and Beta_Total_PassengerKm_2_rh reports the price elasticity of demand for pkm. Note that Price_Transport_rht is a price derived from the weighted sum of the prices of each m mode of transport, such that:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/c1d05f5d-e0ec-4c37-86bf-6984c4f2215f)

where Share_Transport_mode_rhmt refers to the shares of each mode m of transport in total pkm demand and Price_Transport_mode_rhmt denotes prices per pkm for each of the modes of transport (*2).

The total transportation demand is passed to the bottom-up transportation module which computes, among other variables, the demand of public transportation by mode (PassengerKm_Public_transport_rhmt, in million pkm) and the physical energy use for private transportation by fuel (Phy_Energy_Private_transport_rhft, in TJ). These variables are then used by the economic module to compute the expenditure in fuel for private transportation and the expenditure in public transportation. The fuel input by type for private transportation coming from the transport submodule (Phy_Energy_Private_transport_rhftf), is transformed into expenditure in current prices (Consumption_Private_Transport_rhft, in million $) using a set of implicit prices that convert physical energy use into real expenditure (Price_Implicit_Private_transport_rft, in (mill $)⁄TJ) and the price indexes of the different fuels calculated in the production submodule (Price_Private_transport_rft):

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/47642f92-b4c1-4e37-b7b4-1c3e74129d1d)

Similarly, public transportation by mode (PassengerKm_Public_Transport_rhmt) coming from the transport submodule is converted in expenditure in current prices:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/8603cb57-4ab7-45f6-a453-41fe289f7770)

On the other hand, household energy demand for heating/cooling, lighting, appliances etc., is modelled at the level of the single energy categories f: solid fuels, liquid fuels, gas and electricity. The equations for these categories are analogous to the transport equation, but describe expenditure for energy as follows:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/73c4b5e2-3fe0-44a1-89b2-8e426996da6a)

The price of the energy category (Price_HH_Energy_rft) and the efficiency of the building stock for heating (Efficiency_HH_Energy_rt) are both region-specific (*3). Energy expenditure in monetary units is transformed into physical units using implicit prices and prices from the production module.
From the link between the energy module and the household submodule, we can arrive at the amount of money spent on energy and transportation (Consumption_HH_Energy_rhft, Consumption_Private_transport_rhft and Consumption_Public_transport_hrmt). Thus, it is possible to derive the total energy expenditure (Consumption_Non_Durable_Energy_rht) as the sum of all these parts:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/1b365b2f-6496-4deb-a8d3-e5402610efb6)

Given the assumption of full separability between energy and non-energy goods, the total household consumption of non-durable non-energy goods (Consumption_Non_Durable_Non_Energy_rht) can be drawn as a remnant as follows:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/206e4c4c-52a7-4bcc-88ac-28b108959c1b)

These expenditures are distributed among six different non-durable non-energy bundles of goods. In order to allocate the total consumption of non-durable non-energy goods among the different bundles of goods considered, we construct a system of demand equations. Using this approach, we determine the share of a generic bundle of goods m in Consumption_Non_Durable_Non_Energy_rht. Hence, the total expenditure for a generic category of non-energy non-durable consumption (〖Consumption_Non_Durable_Non_Energy_by_category〗_rhmt) is as follows:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/8161f768-8b45-403e-a639-e9a9f48eefcb)

Consumption_Non_Durable_Non_Energy_rht (budget share) for each type of household and region. These weights explain the share of expenditure on each of the different goods as a function of the prices of all bundles of goods and total non-energy non-durable expenditure. 

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/a062a5b4-8775-4daa-b08b-7bd325efc0d8)

where Constant_QUAIDS_rhmt, Beta_QUAIDS_1_mn, Beta_QUAIDS_2_m and Beta_QUAIDS_3_m are terms derived from the estimation of a QUAIDS model (Banks et al., 1997) that have the following interpretations: Constant_QUAIDS_rmnt is a constant that captures region and household type effects on the shares of the different bundles of goods; Beta_QUAIDS_1_mn reflects the effects on the budget share of changes in the own and cross-prices of the different bundles of goods m and n; and, Beta_QUAIDS_2_m and n report the effects on the budget share of the change in households’ expenditure on non-energy non-durable goods. Both Price_QUAIDS_1_rht and Price_QUAIDS_2_rhtare price indices calculated as:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/add8811f-c457-4bf0-abb6-e6ca0235515f)

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/750f48d0-b19c-491e-9a0e-a771e6516993)

As mentioned above, the equations of the household submodule determine consumption in terms of representative households, either one (H=1) or more than one (H>1) depending on each region. Therefore, the vector of consumption expenditure by type of good obtained from the consumption equations for each household type and region must be multiplied by the number of households it represents out of the total households in society (i.e., by its population representativeness). These weights vary over time and are calculated based on information from the economic and socio-demographic modules. Thus, updates of the representativeness of the household types in each region are based on the following data. On the one hand, if H>1, the number of households represented by each of our 60 household typologies varies as a function of demographic and/or economic changes affecting the variables used in their definition. In particular, the socio-demographic module provides, for each region, information on the number of households for 12 different typologies (*4). This information is combined with data on the distribution of income per household type coming from the economic module. Thus, depending on the economic situation and income redistribution, households will move between low- and high-income levels, affecting the demand for goods and services and welfare measures. On the other hand, if H=1, we have only one representative household in the region and, therefore, the data needed is just the total number of households in these regions over the years simulated in WILIAM. This information comes from the demographic module.

The result of the system of equations described in this section is a set of vectors of consumption of 13 categories, for each type of representative households in each region in purchaser pieces Consumption_by_category_rhlt. In order to link these vectors to the IO model, a series of transformation are required. First, the consumption has to be multiplied by the number of households by category in order to get the aggregated consumption by region:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/5965037c-31b5-44b4-8020-bf335f209c6f)

The resulting vectors of aggregated consumption by 13 categories, household type and regions are transformed into vector of household final consumption expenditure by industry (Final_demand_PP_(ri,HFCE,t), which is part of Final_demand_PP_rict) using a set of bridge matrices linking the 13 consumption categories and the 62 industries of WILIAM:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/046df563-363a-4998-bb1c-c11b37e43333)

This vector will be further transformed into a vector of final demand in real terms and basic prices Final_demand_BP_real_(ri,HFCE,t) (see section I-O price model and valuation) and linked to the IO model .

*2 - For private transportation the price index refers to fuel price.

*3 - Another option to deal with prices is combining the energy price and the efficiency variable into one “service” price term.

*4 - Urban single adult with children; urban single adult without children; urban couple with children; urban couple without children; other urban households with children; other urban households without children; rural single adult with children; rural single adult without children; rural couple with children; rural couple without children; other rural households with children; and, other rural households without children.

## The government submodule
The government submodule includes a set of equations which calculate the main components of the government accounts, including the government revenue, expenditure, and the balances and change in the stock of debt. 

The functioning of the government submodule can be summarised in two stages:
1. For every time step, the government makes a prediction of the evolution of nominal GDP and imposes some specific policy objectives for the total revenue to GDP and deficit/surplus to GDP ratios and (by difference) for total expenditure (all in nominal terms).
1. The actual revenue, expenditure, deficit/surplus and change in gross debt are calculated considering the exogenous parameters and the policy variable, as well as the evolution of different endogenous variables in the model.

Thus, the submodule starts with the assumption that the Government of each of the countries/regions of the model (r) forecasts, at the beginning of each time step (year), three key variables:
* The GDP growth for the incoming year: GDP_growth_obj_rt (by the fault is equal to the GDP growth rate in the previous period)
* The objective value for the Deficit/Surplus to GDP ratio: Gov_DeficitSurplus_to_GDP_obj_rt,
* The objective ratio for the total Revenue to GDP ratio:  Gov_Revenue_to_GDP_obj_rt,

These three variables are given exogenously (by default or changed by the user).

These parameters are used to compute government’s objectives in terms of GDP, revenue and budget balance:

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/032a4999-69d0-43d1-b390-db17439ba393)

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/7e6bd964-3c54-4e25-bba4-823d41cb91ca)

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/ed5b4551-5634-4209-a6c6-41908e50d98c)

Once the target values for government deficit/surplus and revenue have been obtained, the total projected expenditure can be calculated as:


### Government revenue

### Government expenditure

### Total government revenue, expenditure and balance

## The production/firms submodule

### The input-output quantity model

## International trade submodule

## Labour submodule

### Value added, gross domestic product and net domestic product

### Gross fixed capital formation and capital stock

### The input-output price model and valuation (nominal/real terms, basic/purchaser prices)

### Link economy-energy

#### From economy to energy

#### From energy to economy

# Data sources
In this subsection specific data sources for calibration and validation processes of the module will be presented. 

## Data for the household/consumption submodule
For EU countries:
* Micro-data surveys:
  * European Union Statistics on Income and Living Conditions (SILC)  from Eurostat (https://ec.europa.eu/eurostat/web/microdata/european-union-statistics-on-income-and-living-conditions); 
  * Household Budget Survey (HBS)  from Eurostat (https://ec.europa.eu/eurostat/web/household-budget-surveys);  
  * Household Finance and Consumption Survey (HFCS)  from European Central Bank (https://www.ecb.europa.eu/pub/economic-research/research-networks/html/researcher_hfcn.en.html).
* National Accounts:
  * Non-financial transactions from Eurostat ([nasa_10_nf_tr](https://appsso.eurostat.ec.europa.eu/nui/show.do?dataset=nasa_10_nf_tr&lang=en)).
  * Final consumption expenditure of households by consumption purpose (COICOP 3 digit) from Eurostat ([nama_10_co3_p3](https://appsso.eurostat.ec.europa.eu/nui/show.do?dataset=nama_10_co3_p3&lang=en)).
* Other secondary sources:
  * Financial balance sheets from Eurostat ([nasa_10_f_bs](https://appsso.eurostat.ec.europa.eu/nui/show.do?dataset=nasa_10_f_bs&lang=en)).
  * Balance sheets for non-financial assets from Eurostat ([nama_10_nfa_bs](http://appsso.eurostat.ec.europa.eu/nui/show.do?dataset=nama_10_nfa_bs&lang=en)).
  * Population change - Demographic balance and crude rates at national level from Eurostat ([demo_gind](http://appsso.eurostat.ec.europa.eu/nui/show.do?dataset=demo_gind&lang=en)).
  * HICP (2015 = 100) - annual data (average index and rate of change) from Eurostat  ([prc_hicp_aind](https://appsso.eurostat.ec.europa.eu/nui/show.do?dataset=prc_hicp_aind&lang=en)).
  * Gross efficiency heat and gross efficiency transport index from Odyssee database (https://www.indicators.odyssee-mure.eu/energy-efficiency-database.html) 
  * Prices of natural gas and electricity (2015) from Eurostat ([nrg_pc_h](https://ec.europa.eu/eurostat/web/energy/data/database)).
  * Prices of fuels (2015) from Weekly Oil Bulletin (https://ec.europa.eu/energy/data-analysis/weekly-oil-bulletin_enhttps://ec.europa.eu/eurostat/web/energy/data/database).
  * Passenger kilometres per mode and country: Global Transportation Demand Development with Impacts on the Energy Demand and Greenhouse Gas Emissions in a Climate-Constrained World, School of Energy Systems, LUT University, Finland, https://doi.org/10.3390/en12203870 (Khalili et al., 2019)
* For non-EU countries: 
  * National Accounts:
  * Final consumption expenditure of households from OECD (https://stats.oecd.org/Index.aspx?DataSetCode=SNA_TABLE5).
  * 14A. Non-financial accounts by sectors from OECD (https://stats.oecd.org/Index.aspx?DataSetCode=SNA_TABLE14A). 
* Other secondary sources:
  * Households' financial assets and liabilities from OECD (https://stats.oecd.org/Index.aspx?DataSetCode=QASA_7HH). 
  * Households and NPISHs final consumption expenditure from World Bank (https://data.worldbank.org/indicator/NE.CON.PRVT.ZS). 
  * Global Consumption Database from World Bank (https://datatopics.worldbank.org/consumption/home).

## Data for the government submodule
Regarding the Government submodule, the main data sources for the parametrisation in the government submodule are Eurostat, OECD and IMF: 
* Annual government finance statistics (code gov_10a) from EUROSTAT (https://ec.europa.eu/eurostat/data/database): 
  * Government revenue, expenditure and main aggregates (gov_10a_main)
  * General government expenditure by function (COFOG) (gov_10a_exp) 
  * Main national accounts tax aggregates (gov_10a_taxag) 
  * Annual financial accounts for general government (gov_10a_ggfa) 
  * Government deficit/surplus, debt and associated data (gov_10dd_edpt1) 
  * Transition from the deficit/surplus to the change in debt (gov_10dd_edpt3) GOVERNMENT SUBMODULE 12 / 16
* General government accounts from the Annual National Accounts of the OECD (https://stats.oecd.org/): 
  * Taxes and social contributions receipts 
  * Government expenditure by function (COFOG) 
  * Government deficit/surplus, revenue, expenditure and main aggregates 
* Financial Accounts of the OECD (https://stats.oecd.org/ ): 
  * 610 - Financial accounts - consolidated - SNA 2008
  * 710 - Financial balance sheets - consolidated - SNA 2006 
* Supply-and Use Tables from the Annual National Accounts of the OECD (https://stats.oecd.org/): 
  * 30 - Supply at basic prices and its transformation into purchasers' prices 
  * 40 - Use at purchasers' prices 
  * 43 - Use at basic prices 
  * 44 - Valuation matrices 
  * OECD Inter-Country Input-Output (ICIO) Tables (https://www.oecd.org/sti/ind/inter-country-inputoutput-tables.htm) 
  * Global Debt Database form the International Monetary Fund https://www.imf.org/external/datamapper/datasets/GDD)

## Data for the firms/production submodule
The core data of the firms/production submodules is the WILIAM MRIO database. This database includes a set of MRIO tables, socioeconomic and environmental accounts which have been built combining information from the ICIO, EXIOBASE and Eora databases. In particular, the EXIOBASE and Eora datasets have been used to disaggregate some of the industries of the ICIO. Accordingly, we have proceeded to disaggregate in the ICIO those industries more relevant for the analysis of decarbonisation pathways such as primary industries, energy sector or transportation. This facilitates the connection with the land, the materials and the energy modules. The outcome of the whole process is a classification that eventually includes 62 sectors (see Table).

The information of the WILIAM-MRIO database has been complemented with data from the EU KLEMS and WORLD KLEMS databases. This information has been used to estimate/calculate some parameters of the firms/production submodule.

Table. WILIAM and NACE Rev. 2 sectors.

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/ffdefffc-97e9-4e73-a219-030f70cfa9d1)

## Data for the international trade submodule
For the case of parametrization of the international trade submodule the data for estimating Armington elasticities have been collected from the World Input Output Database (WIOD). The WIOD comprises as set of time series (2000-2014) of supply, use and MRIO tables for 56 industries (and 56 products in the case of the supply and use tables) and 43 countries plus the rest of the world as an individual region. The WIOD also contains a set of socioeconomic accounts including, among other information, data on deflators. In the next lines we will detail the data treatment for imports and domestic consumption as well as for deflators.

We use the following information from the cited database:

1. International use tables from the WIOD: these tables provide, for each of the users in the Input-Output (IO) framework (industries and final demand components), information on the intermediate and final use of domestic and imported products expressed in millions of current US dollars. In the case of imported products, the use tables report the country of origin and in “free on board prices” (fob) prices. These prices have been transformed to “cost insurance and freight” (cif) prices by distributing the row of “International trade and transportation margins” proportionally across imported goods and countries. 
1. Deflators Socio-Economic Accounts from the WIOD: we have also used the deflators of the Gross Domestic Output (GO_PI) and the Value Added (VA_PI) for the creation of the price variables. The deflators of the Gross Domestic Output have also been used for deflating the intermediate and final use of domestic and imported products from the WIOD and ICIO datasets. These deflators are reported by industry and have been transformed to product deflators, using de markets shares of the supply table, in order to deflate the use tables of WIOD which are product by industry. Note that these deflators are only available for the 43 WIOD countries, therefore the analysis with the ICIO database will be limited to the 43 countries that are included in both databases.

Information on sectoral production Socio-Economic Accounts from the WIOD: Data on intermediate inputs and gross output production by sector, country and year has been obtained from Socio Economic Accounts. As this data is expressed in local currency in local terms, it has been converted to constant U.S dollars for the year 2000.

For bilateral trade data (gravity equation) we have used data from WIOD as well as from ICIO(OECD) and deflation procedure as for the estimation of Armington elasticities, although now the prices of imports are country specific (for the first node we used a single price per product). For prices, we will employ the information already created in the first node for the sectoral domestic price as well as for the aggregated import price.
Regarding the data sources and data collection for the additional covariates for the gravity equation data regarding GDP, GDP per capita, Free trade agreements, common official language, tariffs and distance have been obtained from a squared gravity dataset available at the Centre d´Études Prospectives et d´Information Internationales (CEPII) (Head & Mayer, 2013). 

## Data for the labour submodule
Regarding the labour market submodule, the three main data sources for the econometric analysis are: (i) EUKLEMS database (2019 release), (ii) EUROSTAT and (iii) OECD. EUKLEMS database (Stehrer et al., 2019) provide industry level data for hourly productivity of employees, hourly compensation to employees and socio demographic variables. offering data for the EU27 countries, Japan and USA. National accounts compile data on industry level real gross output (GO_Q in EUKLEMS code), number of hours worked by employees (H_EMPE) as well as compensation of employees (COMP) at current prices among other variables of interest from the year 1995 up to 2017. Labour accounts of EUKLEMS offer data on employment share over the active population by socio demographic groups, namely, young, medium age, old, low-skilled, medium-skilled, high-skilled, female and male workers. In this case, data goes from 2008 up to 2017 although Belgium and Japan provide data since 1999 and 1995 respectively. Data for the United States is provided at the aggregate level, with data available at the industry level. Regarding data coming from national accounts, industry disaggregation in higher than it is for labour accounts. On the other hand, there is no data availability on real gross output for UK, Bulgaria, Cyprus, Spain, Ireland, Malta and Lithuania. Furthermore, variables coming from Labour accounts only present data for aggregated industries while national accounts provide a wider industry disaggregation for manufacturing and service-related activities. National accounts provide data on 43 industries while labour accounts compiles to 18 industry categories in an upper level of aggregation.

For the unemployment term, data for effective unemployment rate and natural rate of unemployment (NAIRU) are obtained from the AMECO database at EUROSTAT, that covers relevant databases for macroeconomic modelling of the EU countries. In this case, annual data for EU27 countries and non-EU countries as Montenegro, North-Macedonia, Serbia, Turkey, Iceland, Norway, Switzerland, Australia, New Zealand, Australia and United States is provided for the years 1995 to 2019. Besides that, other general aggregate variables are used. That comprises the inflation rate or consumer price index (for P_(k,t)^CP) which is obtained from OECD database (Consumer price indices (CPIs) - Complete database, (https://stats.oecd.org/) and goes from the year 1995 to 2018. This last variable is specified as an index with base or reference year being set up at 2015.

# Implemented policies
In this section we list some of the policies parameters of the economic module.
* Interest rate paid for debt (units: rate).
* Exogenous Government deficit/surplus to the GDP.
* Average hours worked per worker (units: millions).
* Tax rate on operating surplus (benefits) (units: rate).
* Net tax rate on output (units: rate).
* Tax rate on products of the base year (t=0) (units: rate).
* Tax rate for domestic products (units: rate).
* Tax rate for imported products (units: rate).
* Tax rate on income by region, household type and year (units: rate).
* Tax rates on wealth respectively (units: rate).

# Key outputs
* Change in the stock of gross debt.
* Effect of capital consumption due to damages.
* Actual capital stock in real terms.
* Consumption of appliances.
* Consumption of durable goods by region.
* Household energy demand by fuel.
* Consumption of housing services.
* Expenditure on energy and transportation.
* Total household consumption of non-durable non-energy goods.
* Consumption of non-durable goods.
* Expenditure in current prices for private transport.
* Total expenditure for private transport.
* Expenditure in current prices for public transport.
* Total expenditure in public transport.
* Total consumption.
* Total consumption of vehicles in real terms.
* Consumption of vehicles.
* Consumption by category.
* Disposable income.
* Total employment (units: thousands).
* Employment (units: thousands).
* Exports in real terms.
* Final demand in real terms at basic prices.
* Final demand in real terms at purchaser prices.
* Gross Domestic Product in real terms.
* Real gross fixed capital formation at purchaser prices.
* Ratio of government deficit/surplus to GDP (units: rate).
* Government actual deficit/surplus at the end of the period.
* Actual value of government expenditure at the end of the period.
* Government revenue.
* Gross operating surplus in real terms.
* Gross value added in real terms.
* Imports in real terms.
* Labour compensation in real terms.
* Net Domestic Product.
* Output in real terms.
* Consumer price index (units: index).
* Production price (units: index).
* Unemployment rate (units: rate). 

# References
