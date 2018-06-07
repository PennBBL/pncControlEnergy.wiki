Welcome to the pncControlEnergy wiki!

## Abstract: 
The human brain needs to transition from baseline to executive system activation to support executive control tasks (e.g., working memory). However, how does white matter structure evolves to facilitate this transition to further support executive function development is not well understood. Here, with 803 youths (ages 8-23) who underwent diffusion imaging as part of the Philadelphia Neurodevelopment Cohort and based on network control theory, we calculated the optimal input signals (i.e., control energy) to drive the transition from baseline to the target state (i.e., executive system activation) for each subject. We demonstrated that with development, the transition trajectory was optimized and the control energy needed for the transition decreases. Moreover, the control energy of frontalparietal system is negatively related to execution performance. Taken together, these results reveal a possible mechanism of human brain executive function development that preferentially optimizes the transition from baseline to executive system activation state.

## Run the codes according to the order:

### 1st_SubjectFilter_BehaviorActivationExtract.R: 
Select our sample according to some criteria and extract brain activation data. 
<br>&emsp; ```Inclusion criteria: fsFinalExclude = 0; dti64ProtocolValidationStatus = 1; b0ProtocolValidationStatus = 1; dti64Exclude = 0; healthExcludev2 = 0; ltnExcludev2 = 0. Finally, 949 subjects remaining, which were used in our study.```
<br>&emsp; ```Further calculating the mean working memory activation (2back-0back contrast) of all 949 subjects, which was used as the target state for all subjects in the following control analysis. Based on the criteria nbackExclude == 0 and nbackZerobackNrExclude == 0, only 860 subjects' activation data was available. And 183 subjects have NAN values which was caused by failure to cover the whole brain during scanning. Finally, the activation data of 677 subjects were averaged.``` 
<br>&emsp; ```The activation value of NAN is because of the scanning failed to cover the whole brain.``` 
<br>&emsp; ```Extracting demographics, total brain volume, head motion during diffusion scanning and in-scanner n-back task performance.``` 

### 2nd_Matrix_Extraction_Remove_BrainStem.m 
Copying FA matrices and removing the brain stem from the matrix for all 949 subjects, resulting of a 233*233 matrix for each subject.

### 3rd_Energy_Calculation: 
Matlab codes to calculate the control energy. All subjects mean activation was used as his/her specific target. FA matrices were used here as main results, which is consistent with our previous work (Graham et al., Current Biology, 2017; Gu et al., NeuroImage, 2017; Jeni et al., 2018). 
1. EnergyCal_FA_All0Ini_ActivaMeanTarget.m 
   <br>&emsp; ```Initial state: all 0 in whole brain; Target state: mean working memory activation. ```
   <br>&emsp; ```Finally, a 949*233 energy matrix was created, representing the energy placed on each region for each subject to transition from initial state to target state.```
2. EnergyCal_FA_All0Ini_ActivaMeanTarget_NullNetworks.m
   <br>&emsp; ```Compared to 1, here we used null networks that preserves the nodal degree and strength but destroys the network topology structure. Repeated 100 times. Null networks were created using the BCT function null_model_und_sign.m.```
3. EnergyCal_FA_All0Ini_ActivaMeanTargetRandom.m
   <br>&emsp; ```Compared to 1, here we shuffled the mean activation across nodes. Repeated 100 times.```
4. EnergyCal_FA_All0Ini_ActivaIndiviZScoreTarget_VaryRho.m: 
   <br>&emsp; ```Try different Rho parameters: 0.1, 0.2, 0.5, 0.8, 2, 5, 8, 10; the parameters range followed Jeni's paper. We used this data to explore whether the results will be impacted by parameter rho.```
5. EnergyCal_FA_All0Ini_ActivaIndiviZScoreTarget_VaryT.m: 
   <br>&emsp; ```Try different T parameters: 0.1, 0.2, 0.5, 0.8, 2, 5, 8, 10; the parameters range followed Jeni's paper. We used this data to explore whether the results will be impacted by parameter T.```

### 4th_Extract_WholeBrainStrength.m
We regressed the whole brain connection strength (i.e., the sum of all connection values) in all the statistical analysis. Here, we extract the whole brain connection strength of FA matrices. 

### 5th_Energy_AgeCognition_Effects.R
Age and cognition effect of energy. Generalized additive model, which assesses a penalty with increasing nonlinearity to avoid overfitting the data, was used for statistics, because age effect is non-linear.
1. Visualize the energy for each Yeo system 
<br>&emsp; ```We expect the frontal parietal system, which is responsible for executive control, will present high control energy```
2. Age effect of the nodal average energy, and Yeo system average energy across all subjects
<br>&emsp; ```As 8-22 ages is characterized rapid development of executive control, we expect the control energy needed for the transition will decrease with development. ```
3. Cognition (i.e., n-back in-scanner task performance) effect of Yeo system average energy across all subjects
<br>&emsp; ```We expect subjects with better executive abilities need less energy to arrive the target state (i.e., executive control activation sate)```
<br>&emsp; ```One subjects did not have cognition scores, so only 802 subjects here.```

### 6th_AgeCognitionEffects_Validation
#### Controlling confounding factors
1. Test whether the age and cognition effects exist in the null networks that preserves nodal degree and strength but destroy the topological structure, to demonstrate the age and cognition effects were related to the topological structure of brain networks.
2. Test whether the age/cognition effects exist after shuffling the target state across the nodes, to demonstrate the age and cognition effects of energy were specific to working memory target state.
3. Test whether the age/cognition effects exist after controlling average controllability, modal controllability and modularity accordingly.
4. There is no correlation between energy and activation across all subjects, therefore, the age and cognition effects were not related to the activation.
5. Varying rho and T parameters to see whether the age and cognition effects still exist. The range of both rho and T is [0.1 0.2 0.5 0.8 1 2 5 8 10].

### 7th_PredictAge


## Note:
g_ls.m is a funtion that will be used in the Maltab scripts here. PSOM (http://psom.simexp-lab.org/) is used for parallelization when calculating all subjects' energy metrics. I recommend to set path /data/jux/BBL/projects/pncControlEnergy/scripts/MatlabToolbox/PANDA_1.3.1_64. g_ls.m and PSOM are included in this folder.