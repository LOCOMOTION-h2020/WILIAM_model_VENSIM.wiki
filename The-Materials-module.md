# General description
The Materials module is structured into (1) the Metal submodules (Fe, Cu, Ni and Al), (2) the Fossil fuels submodules (natural gas, crude oil, and coal) the (3) Uranium submodule, and (4) the submodules of Material requirements of green energy technologies (for solar PV, wind onshore, wind offshore and electric batteries). The Figures included in the desciption present the relationship to other modules of WILIAM.
 
The Metals and Fossil fuel submodules (1-2) work in one global region and mainly interact with the Economy and Energy modules of WILIAM. The main purpose of the Materials module is to model the extraction, and availability of resources and their prices. The price signal is than delivered to the Economy module. In the case of the Fossil fuels submodules, the price signal is part in the calculation of a final energy demand, which is delivered to the Energy module. The Energy module calculates how the final energy demand will be met (different energy technologies) and calculates the primary energy demand by commodity, which is delivered back to the Fossil fuel submodule. In the case of the metals the prices calculated in the Metal submodules, they are linked to the Economy module, where a certain price triggers a certain level of economic activity (calculating final demand), the final demand in monetary units is translated back into material demand (physical units) for different metals. 

For uranium (3), an approach based on depletion curves identified in the literature was applied. Depletion curves represent extraction levels compatible with geological constraints as a function of time, which are adapted since uranium demand in WILIAM is endogenous. Hence, there is no feedback with economy for uranium, but just material-energy feedback which constrains nuclear capacity expansion and use when uranium reaches maximum physical extraction. For each of the key “green” technologies, most representative technologies in the market were selected, considering their present and foreseen performance.

The submodules of Material requirements of energy technologies (4) cover two main objectives: first, they are the basis for the computation of the endogenous and dynamic EROI of the green technologies (cf. section, 4.9.5; second, they allow to compare the cumulative primary demand of minerals for green technologies with current estimated mineral endowments (reserves and resources).

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/7812f2f6-9718-4e90-95cd-faddb7bc86a0)

Figure: Overview of the Materials Submodules with linkages to other modules of WILIAM.

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/6a637471-57b5-4e5a-97b4-e4f6dbcf7f61)

Figure: Relation of fossil fuel module with the rest of the WILIAM model.

![image](https://github.com/LOCOMOTION-h2020/WILIAM_model_VENSIM/assets/152373145/10955a22-024a-40a4-bc50-43a743bde6f0)

Figure: Relation of the Metals Submodules with the rest of WILIAM.

# Methodological approach

 
# Data sources

# Implemented policies

# key outputs

# References
