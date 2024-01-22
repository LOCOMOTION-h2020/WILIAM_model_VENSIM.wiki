# General description of WILIAM model

WILIAM is a system dynamics policy-simulation model, descendent from the MEDEAS model (Capellán-Pérez et al., 2020) which has been designed to explore long-term decarbonization pathways within planetary boundaries by addressing a series of limitations of existing IAMs. In fact, despite the high number of IAMs, many share several relevant and disputable hypotheses/characteristics. The main shortcomings aimed to be addressed with WILIAM are:
* Lack of plurality/simplified representation of economic processes typically based on optimization.
* Equilibrium dynamics.
* Aggregate production functions and representative agents (Hardt & O’Neill, 2017; Scrieciu et al., 2013).
* Future energy transitions modelled as demand-driven transformations (assumption of future high energy availability at affordable cost, both for renewables and non-renewables).
* The neglect of implications of future energy investments required to achieve the transition to renewables for the entire system Energy Return on Energy Investment of the full system (Capellán-Pérez et al., 2019).
* Difficulties to reach 100% renewable systems.
* Underestimation of the damages caused by climate change.
* The absence of the material dimension and key sustainability dimensions other than climate change.

WILIAM focuses on the detailed representation of the economic processes following a Dynamic Econometric Input-Output approach and consistently linking the economic and biophysical spheres according to the principles of Ecological Macroeconomics. WILIAM follows a complex system approach, in which the interactions between dimensions are more relevant than the complexity within each module. System Dynamics allows to capture complex feedback loops and nonlinear relationships among social, economic, and environmental variables. 

WILIAM comprises 8 modules of Earth and human systems: (1) Demography, (2) Society, (3) Economy, (4) Finance, (5) Energy, (6) Materials, (7) Land and Water, and (8) Climate. Figure 12 shows the structure overview with the main linkages between modules. Different modules reach different levels of detail and complexity. WILIAM starts to run in 2005 and typically runs until 2060, although the simulation horizon may be extended to 2100. WILIAM is a multiregional model which blends top-down and bottom-up (end-use) modelling approaches, and it integrates knowledge and methods from different disciplines aiming to capture the main dynamics between human and natural systems. This comprehensive integration is particularly relevant when modelling disruptive scenarios involving significant shifts in economic structure, social values, norms, and individual behaviour. Indeed, the ultimate goal of WILIAM is to explore the social, economic, and environmental implications at the global and regional levels of long-term socio-ecological transition pathways, considering biophysical planetary limits as well as socio-economic constraints. The validation of the model has been carried out following several of the usual validation procedures of models in system dynamics (Barlas, 1996; Sterman, 2000). The historical data has been used for a first validation, and the results will also be compared with other models. 

![image](https://github.com/LOCOMOTION-h2020/WILIAM-model-tools/assets/152373145/50aa5fb5-3c86-4736-a21b-3a5782aee07d)

Figure: WILIAM (v1.1) simplified structure overview. Main linkages between modules

Below is a summary of the main characteristics of WILIAM model:

* Open source (MIT license).
* Modular structure. 
* Detailed geographical coverage: multi-regional world model with 8 global regions and the integration of the 27 EU countries individually for some dimensions.
* Modules for demography and society, which allow to consider feedbacks such as migration and the effects of climate change on population. 
* The economy is represented by a dynamic econometric model covering 35 regions, with detailed representation of consumption (including 60 household’s types), production (based on input-output tables of 62 sectors), government (including collection of taxes + public expenditures), investment, labour, international trade and financial dimensions.
* Transport: a detailed representation of passenger transport including 11 transport modes, 10 power trains and a portfolio of behavioural policies.
* Energy supply: representation with high detail of the full energy supply-chain through the main refinery, transformation, and supply processes.
* Variability of renewables keeps track of sub-annual time scale effects on annual energy balances depending on the current power system setup of build-up of generation capacities and flexibility capacities (demand-side management, storage, sector coupling, hydrogen and synthetic fuels).
* Computation of the EROI of the full system considering the EROI and material requirements of green technologies, which feedbacks the energy demand. 
* Techno-sustainable potentials of renewables considering biophysical, geographical, natural resources and EROI constraints.
* Modules of fossil fuels and metals fully integrated with Energy and Economy modules. The models are driven by a demand-price mechanism in which a higher price 1) reduces the demand for materials, and 2) triggers investment to increase the material extraction capacity, limited by available resources and increasing depletion rates. 
* Land-use module including human food, energy, and climate interactions, thus allowing endogenizing land-based renewable potentials (solar and bioenergy), considering the agriculture and land related emissions, and the effects of climate change on biophysical variables such as crop yields. 
* Water module: main outputs are water availability and water stress based on demand and supply.
* Climate module converting emissions coming from the other modules in changes in main climate variables, such as mean temperature change and sea level rise.
* Climate change impacts on capital stock and labour productivity.
* The improvement in scenario assessment by integrating demand management policies across modules, particularly for passenger transport and diets.
* A rich portfolio of conventional and heterodox policies (CO2 taxes, basic income, behavioural changes, working time reduction, recycling, etc.) aiming at being able to simulate a broad range of narratives, such as Green Growth, Green Deal and Post-growth/Degrowth.

# References
* Barlas, Y. (1996). Formal aspects of model validity and validation in system dynamics. System Dynamics Review, 12(3), 183–210. https://doi.org/https://doi.org/10.1002/(SICI)1099-1727(199623)12:3<183::AID-SDR103>3.0.CO;2-4
* Capellán-Pérez, I., de Blas, I., Nieto, J., de Castro, C., Miguel, L. J., Carpintero, Ó., Mediavilla, M., Lobejón, L. F., Ferreras-Alonso, N., Rodrigo, P., Frechoso, F., & Álvarez-Antelo, D. (2020). MEDEAS: a new modeling framework integrating global biophysical and socioeconomic constraints. Energy & Environmental Science, 13(3), 986–1017. https://doi.org/10.1039/C9EE02627D
* Capellán-Pérez, I., de Castro, C., & Miguel González, L. J. (2019). Dynamic Energy Return on Energy Investment (EROI) and material requirements in scenarios of global transition to renewable energies. Energy Strategy Reviews, 26, 100399. [https://doi.org/https://doi.org/10.1016/j.esr.2019.100399](https://doi.org/https:/doi.org/10.1016/j.esr.2019.100399)
* Hardt, L., & O’Neill, D. W. (2017). Ecological Macroeconomic Models: Assessing Current Developments. Ecological Economics, 134, 198–211. [https://doi.org/https://doi.org/10.1016/j.ecolecon.2016.12.027](https://doi.org/https:/doi.org/10.1016/j.ecolecon.2016.12.027)
* Scrieciu, S., Rezai, A., & Mechler, R. (2013). On the economic foundations of green growth discourses: the case of climate change mitigation and macroeconomic dynamics in economic modeling. WIREs Energy and Environment, 2(3), 251–268. [https://doi.org/https://doi.org/10.1002/wene.57](https://doi.org/https:/doi.org/10.1002/wene.57)
* Sterman, J. D. (2000). Business dynamics: systems thinking and modeling for a complex world.


