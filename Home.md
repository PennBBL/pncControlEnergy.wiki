Welcome to the pncControlEnergy wiki!

## Abstract: 
Working memory capacity develops rapidly during adolescence, and failures of working memory are associated with both risk-taking behaviors and psychopathology. However, it remains relatively unknown how brain structural networks mature during this critical period to facilitate energetically demanding transitions to activation states necessary for working memory performance. In a sample of 946 human youths (ages 8-23) who completed both diffusion imaging and a working memory fMRI task as part of the Philadelphia Neurodevelopment Cohort, we capitalized upon recent advances in network control theory in order to calculate the control energy necessary to achieve a working memory activation state given the existing structural network topology.  We found that with development, the control energy required to transition to the working memory target state declined, especially in frontoparietal and default mode systems. Moreover, the whole-brain control energy pattern contains sufficient information to make accurate predictions about individuals’ brain maturity across development. Our results could not be explained by changes in general network control properties or network modularity. Taken together, these results reveal a mechanism by which structural networks develop during adolescence to facilitate the instantiation of activation states necessary for executive function. 

## Run the codes according to the order:

### 1st_SubjectFilter.R: 
Selecting our sample (i.e., 949 subjects), and extracting brain activation data and behavior data. 
<br>&emsp; ```Inclusion criteria: fsFinalExclude = 0; dti64ProtocolValidationStatus = 1; b0ProtocolValidationStatus = 1; dti64Exclude = 0; healthExcludev2 = 0; ltnExcludev2 = 0. Or the remaining 949 subjects, 3 subjects were excluded because one brain region was missing during the brain parcellation. Finally, a sample of 946 subjects was created.```

### 2nd_Matrix_Extraction_Remove_BrainStem.m 
Copying probabilistic matrices and removing the 192th region (i.e., lateraloccipital_2_L) from the matrix for all 946 subjects, resulting in a 232*232 matrix for each subject. We removed this region because it was missing in 18 subjects' brain parcellation map. 

### 3th_ActivationBehaviorExtract.m 
We calculated all 946 subjects' average working memory activation (2back>0back contrast), which was used as all subjects' target state in the following control analysis. 
<br>&emsp; ```Based on the criteria nbackExclude == 0 and nbackZerobackNrExclude == 0, only 857 subjects' activation data was available. And 182 subjects have NAN values which was caused by failure to cover the whole brain during n-back scanning. Finally, the activation data of 675 subjects were averaged.```
<br>&emsp; ```Then, we extracted the demographics, total brain volume, head motion during diffusion scanning and in-scanner n-back task performance.``` 

### 4rd_Energy_Calculation: 
Matlab codes to calculate the control energy. Mean working memory activation was used as all subjects' target state. Connection probabilistic matrices based on FSL's probabilistic tractography were used, which allowed us to model up to two crossing fibers per voxel compared to tensor-based deterministic approaches (Behrens et al., Nature Neuroscience, 2003; Behrens et al., NeuroImage, 2007; Graham et al., NeuroImage, 2018; Gong et al., Cerebral Cortex, 2009). 
1. EnergyCal_All0Ini_ActivaMeanTarget.m 
   <br>&emsp; ```Initial state: all 0 in whole brain; Target state: mean working memory activation. ```
   <br>&emsp; ```Finally, a 949*232 energy matrix was created, representing the energy each region needed to transition from initial state to target state for all subjects.```
2. EnergyCal_All0Ini_ActivaMeanTarget_NullNetworks.m
   <br>&emsp; ```Compared to script 1, here we used null networks that simultaneously preserves the degree and strength distribution. We Repeated 100 times. Null networks were created using function null_model_und_sign.m of BCT (https://sites.google.com/site/bctnet/). The script for generating null networks is in folder 'NullNetworks'.  ```
3. EnergyCal_All0Ini_ActivaMeanTargetShuffled.m
   <br>&emsp; ```Compared to script 1, here we shuffled the mean activation across nodes randomly. We repeated 100 times.```
4. EnergyCal_All0Ini_ActivaIndiviZScoreTarget_VaryRho.m: 
   <br>&emsp; ```Try different rho parameters: 0.1, 0.2, 0.5, 0.8, 2, 5, 8, 10. We used this data to explore whether the results will be impacted by parameter rho.```
5. EnergyCal_All0Ini_ActivaIndiviZScoreTarget_VaryT.m: 
   <br>&emsp; ```Try different T parameters: 0.1, 0.2, 0.5, 0.8, 2, 5, 8, 10. We used this data to explore whether the results will be impacted by parameter T.```

We also used other physiologically plausible activation target states, based on cognitive systems specified a priori (Yeo et al., 2011, J Neurophysioi), as validation.

6. EnergyCal_All0Ini_FP1_OnlyConstrainFP.m
   <br>&emsp; ```Frontoparietal system activation as target state: the values of regions in frontoparietal system were 1, while the values of regions in other systems were 0. We only constrain frontoparietal system.```
7. EnergyCal_All0Ini_DM1_OnlyConstrainDM.m
   <br>&emsp; ```Default mode system activation as target state: the values of regions in default mode system were 1, while the values of regions in other systems were 0. We only constrain default mode system.```
8. EnergyCal_All0Ini_Motor1_OnlyConstrainMotor.m
   <br>&emsp; ```Motor system activation as target state: the values of regions in motor system were 1, while the values of regions in other systems were 0. We only constrain motor system.```

### 5th_Energy_CompareToNullNetworks.R
Comparing the control energy with real networks to those obtained from the corresponding null networks at whole brain average level. 
<br>&emsp; ```We hypothesized that the real brain network need less energy compared to the null network, because of the optimised topological structure.```

### 6th_Extract_WholeBrainStrength.m
Extracting the total connection strength (i.e., the sum of all connection values) of probabilistic network, which was used as covariate in the statistical analysis. 

### 7th_Energy_AgeEffects.R
Age effects of control energy to reach working memory target state at whole-brain, Yeo system and nodal level across all subjects. Generalized additive model, which assesses a penalty with increasing nonlinearity to avoid overfitting the data, was used for statistics, because age effect is non-linear.
<br>&emsp; ```As 8-23 ages is characterized rapid development of executive control, we expect the control energy needed for the transition decreases with development. ```

### 8th_AgeEffects_Validation
#### Controlling confounding factors
1. 1st_Energy_Effects_NullNetworks.R 
<br>&emsp; ```Test whether the age effects exist in the null networks that preserves distribution of degree and strength, to demonstrate the age effects were related to the topological structure of brain networks.```
2. 2nd_Energy_Effects_ShuffledTarget.R
<br>&emsp; ```Test whether the age effects exist after shuffling the target state across the nodes, to demonstrate the age effects of energy were specific to working memory target state.```
3. 4th_Energy_Effects_RegressModCon.R
<br>&emsp; ```Test whether the age effects exist after controlling modal controllability.```
4. 6th_Energy_Effects_RegressModularity.R
<br>&emsp; ```Test whether the age effects exist after controlling modularity Q index.```
5. 7th_Vary_Rho_T_AgeEffects.R
<br>&emsp; ```Varying rho and T parameters to see whether the age effects still exist. The range of both rho and T were both [0.1 0.2 0.5 0.8 1 2 5 8 10].```
6. 8th_Energy_AgeEffects_FP1_OnlyConstrainFP.R
<br>&emsp; ```Age effects of control energy to reach the frontoparietal system activation.```
7. 9th_Energy_AgeEffects_DMN1_OnlyConstrainDM.R
<br>&emsp; ```Age effects of control energy to reach the default mode system deactivation.```
8. 10th_Energy_AgeEffects_Motor1_OnlyConstrainMotor.R
<br>&emsp; ```Age effects of control energy to reach the motor system activation.```

### 9th_PredictAge
Individualized prediction of brain maturity using the pattern of whole-brain control energy.
1. 1st_EnergyAgeCognition_SaveMat.R:
<br>&emsp; ```Extracting energy, demographics, and total network strength for prediction analysis.```
2. 2nd_AgePrediction_Energy_2Fold.py
<br>&emsp; ```Predict brain maturity using whole-brain control energy pattern, 2-fold cross-validation/split-half was used here. We first sorted the subjects according to the age and split the subjects into two halves, the first one is (1st, 3rd, 5th, ...) and the second one is (2nd, 4th, 6th, ...).```
<br>&emsp; ```We applied permutation testing (i.e., 1,000 times) to evaluate the significance of the prediction accuracy.```
3. 3th_Prediction_Sig.m
<br>&emsp; ```Calculating the significance of the prediction accuracy based on the results of permutation testing.```
4. 4th_Weight_AllSubjects.py
<br>&emsp; ```Using all subjects to calculate a contribution map of prediction.```
5. 5th_AgePrediction_Energy_2Fold_RandomCV.py
<br>&emsp; ```Validate the prediction using random split half, which was repeated 100 times and then averaged.```

## Note:
g_ls.m is a funtion that will be used in the Maltab scripts here. PSOM (http://psom.simexp-lab.org/) is used for parallelization when calculating all subjects' energy metrics. I recommend to set path /data/jux/BBL/projects/pncControlEnergy/scripts/MatlabToolbox/PANDA_1.3.1_64. g_ls.m and PSOM are included in this folder.