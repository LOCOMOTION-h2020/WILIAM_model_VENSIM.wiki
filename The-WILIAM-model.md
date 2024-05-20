# General description of WILIAM model

WILIAM is a system dynamics policy-simulation model, descendent from the MEDEAS model (Capellán-Pérez et al., 2020), which is been developed to capture the socioeconomic implications of the energy transition(s) accounting for biophysical constraints. 

WILIAM comprises 8 modules of Earth and human systems: (1) Demography, (2) Society, (3) Economy, (4) Finance, (5) Energy, (6) Materials, (7) Land and Water, and (8) Climate. **Figure 1** shows the structure overview with the main linkages between modules. Different modules reach different levels of detail and complexity. WILIAM starts to run in 2005 and typically runs until 2060, although the simulation horizon may be extended to 2100. WILIAM is a multiregional model which blends top-down and bottom-up (end-use) modelling approaches, and it integrates knowledge and methods from different disciplines aiming to capture the main dynamics between human and natural systems. WILIAM follows a complex system approach, in which the interactions between dimensions are more relevant than the complexity within each module. System Dynamics allows to capture complex feedback loops and nonlinear relationships among social, economic, and environmental variables. 

This comprehensive integration is particularly relevant when modelling disruptive scenarios involving significant shifts in economic structure, social values, norms, and individual behaviour. Indeed, the ultimate goal of WILIAM is to explore the social, economic, and environmental implications at the global and regional levels of long-term socio-ecological transition pathways, considering biophysical planetary limits as well as socio-economic constraints. The validation of the model has been carried out following several of the usual validation procedures of models in system dynamics (Barlas, 1996; Sterman, 2000). The historical data has been used for a first validation, and the results will also be compared with other models. 

![WILIAM 1 3 BETA](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/c027a369-0319-4fd0-85f8-3ea71ec962d8)
**_Figure 1: WILIAM (v1.3) inter-module diagram_**

![imagen](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/12a95ecc-4e08-4a80-af03-a95730523ebb)
**_Figure 2: WILIAM regions. For some modules, the EU27 is further disaggregated by member state._**

## Main characteristics

Below is a summary of the main characteristics of the WILIAM model:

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

## Model development motivation
Despite countless IAMs have been developed in the decades since the pioneering World3 model was created in the early 1970s (Meadows et al. 1972) and great advances have been made in the field since then, many IAMs share a core set of assumptions whose validity is being disputed in the scientific community, leaving scope for improvement. WILIAM aims to focus on the following:

![imagen](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/2d81b6cc-e15f-4ea3-9dd0-36eed693ffcf)

# References
* Barlas, Y. (1996). Formal aspects of model validity and validation in system dynamics. System Dynamics Review, 12(3), 183–210. https://doi.org/https://doi.org/10.1002/(SICI)1099-1727(199623)12:3<183::AID-SDR103>3.0.CO;2-4
* Capellán-Pérez, I., de Blas, I., Nieto, J., de Castro, C., Miguel, L. J., Carpintero, Ó., Mediavilla, M., Lobejón, L. F., Ferreras-Alonso, N., Rodrigo, P., Frechoso, F., & Álvarez-Antelo, D. (2020). MEDEAS: a new modeling framework integrating global biophysical and socioeconomic constraints. Energy & Environmental Science, 13(3), 986–1017. https://doi.org/10.1039/C9EE02627D
* Meadows, Donella H., Dennis L. Meadows, Jorgen Randers, y William W Behrens III. The Limits to Growth. New York (USA): Universe Books, 1972.
* Sterman, J. D. (2000). Business dynamics: systems thinking and modeling for a complex world
