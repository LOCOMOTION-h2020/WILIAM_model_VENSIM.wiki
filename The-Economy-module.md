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

### Household income and wealth

### Household consumption

#### Consumption of durables

#### Consumption of non-durables

## The government submodule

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
