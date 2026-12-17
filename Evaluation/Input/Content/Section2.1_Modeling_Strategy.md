The general concept of building a PBPK model has previously been described by Kuepfer et al. ([Kuepfer 2016](#main-references)). Data regarding the relevant anthropometric (height, weight) and physiological parameters (e.g. blood flows, organ volumes, binding protein concentrations, hematocrit, cardiac output) in adults was gathered from the literature and has been previously published ([PK-Sim Ontogeny Database](#main-references)). This information was incorporated into PK-Sim® and was used as default values for the simulations in adults.

The applied activity and variability of plasma proteins and active processes that are integrated into PK-Sim® are described in the publicly available PK-Sim® Ontogeny Database or otherwise referenced for the specific process ([Schlender 2016](#main-references)).

The dabigatran PBPK model was developed using a stepwise modeling strategy. First, an intravenous dabigatran model was established to describe distribution and elimination processes, including UGT2B15-mediated glucuronidation of dabigatran to dabigatran glucuronide as well as the renal clearance of both entities. 

As many clinical reports provide "total dabigatran" = (dabigatran + dabigatran glucuronide) plasma concentrations instead of dabigatran glucuronide measurements, an observer for "dabigatran sum" was incorporated and used in parameter identifications. In addition, observers for fraction excreted to urine following intravenous administration of dabigatran (for dabigatran glucuronide) and fraction excreted to urine following oral administration of dabigatran etexilate (for dabigatran and dabigatran glucuronide) were implemented. 

Then, the model was extended to include the orally administered prodrug dabigatran etexilate. This step required incorporation of P-gp-mediated transport affecting its absorption and CES1/CES2-mediated prodrug activation to produce dabigatran. 

The respective contributions of CES1 and CES2 were informed by data from the RE-LY trial ([Paré 2013](#main-references)), reporting that patients carrying 2 minor CES1 alleles (modeled as complete loss of CES1 activity) show a 28% reduction of their total dabigatran plasma concentration trough values (dabigatran + dabigatran glucuronide). 

Furthermore, the data of one clinical DDI study investigating the effect of rifampicin-mediated P-gp induction on the pharmacokinetics of dabigatran ([Härtter 2012](#main-references) was included to provide additional information on the impact of P-gp on dabigatran PK. 

Unknown parameters were identified using the PK‑Sim® Parameter Identification module. Model evaluation included comparison of predicted versus observed concentration–time profiles, goodness-of-fit plots, and geometric mean fold error (GMFE) analysis.

Details about input data (physico-chemical, *in vitro* and clinical) can be found in [Section 2.2](#methods-data).

Details about the structural model and its parameters can be found in [Section 2.3](#model-parameters-and-assumptions).
