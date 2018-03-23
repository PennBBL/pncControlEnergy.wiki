Welcome to the pncControlEnergy wiki!

## Abstract: 
The human brain needs to transition from baseline to executive system activation to support executive control tasks (e.g., working memory). However, how does white matter structure evolves to facilitate this transition to further support executive function development is not well understood. Here, with 803 youths (ages 8-22) who underwent diffusion imaging as part of the Philadelphia Neurodevelopment Cohort and based on network control theory, we calculated the optimal input signals (i.e., control energy) to drive the transition from baseline to the target state (i.e., executive system activation) for each subject. We demonstrated that with development, the transition trajectory was optimized and the control energy needed for the transition decreases. Moreover, the control energy of frontalparietal system is negatively related to execution performance. Taken together, these results reveal a possible mechanism of human brain executive function development that preferentially optimizes the transition from baseline to executive system activation state.

## Run the codes according to the order:

### 1st_SubjectFilter_ActivationExtract.R: 
Select our sample according to some criteria and extract brain activation data. 
<br>Especially, we removed 10 regions from the 233 brain regions because these 10 regions was missing data in more than 9 subjects (1% subjects).
<br>&emsp; ```Inclusion criteria: fsFinalExclude = 0; dti64ProtocolValidationStatus = 1; b0ProtocolValidationStatus = 1; dti64Exclude = 0; healthExcludev2 = 0; ltnExcludev2 = 0. Finally, 949 subjects remaining.```
<br>&emsp; ```Further select subjects according to 2back-0back activation data: nbackExclude == 0; nbackZerobackNrExclude == 0, 860 subjects remaining. Then, we removed 3 subjects whose activation data in 233 regions were all NAN, 857 subjects remaining. Then, we remove 10 regions with NAN in more than 9 subjects (1% subjects). Finally, we remove 54 subjects still with activation value of NAN. So, 803 subjects were used in our study.```

### 2nd_Copy_FA_volNormSC_Matrices.sh:
Copy FA matrices and volume corrected streamline count matrices


### 3rd_Matrix_Extraction_Remove_BrainStem.m: 
Matlab code to remove the brain stem from the FA and volume corrected SC matrix, so the matrices will be 233*233.
<br>; ```Specially, a .mat file named ScanID_MatrixOrder.mat was created, containing the order of all subjects' matrices and this is also the subjects' order in the energy matrix created in the 4th step.```
<br>Especially, here we checked the subjects' order of matrices are the same with that of activation data.
<br>&emsp; ```So, in the 5th step, the behavior data should follow this order to facilitate the comparison between energy and activation/behavior.``` 

### 3rd_Extract_Activation.R: 
R code to extract brain activation (677 subjects in all), which will be the target state of control analysis.
<br>&emsp; ```As working memory is a key element of executive function, we calculated the 2back-0back activation as target state.```
<br>&emsp; ```Inclusion criteria: within 949 subjects, with excluding criteria nbackExclude = 0 and nbackZerobackNrExclude = 0, 860 subjects remained. Then, removing subjects with activation values of NAN, 677 subjects remained. We saved all 677 subjects' 2back-0back activation as a 677*233 matrix and also saved their index. The index was used later to select the 677 subjects' matrices from all 949 subjects. We also calculated the average activation of these 677 subjects.```

### 4th_Energy_Calculation: 
Matlab codes to calculate the the control energy. FA matrices were used in the main analysis and volume corrected SC matrices were used as validation. We explored two situations: 1) each subject use their own specific activation as target, so only 677 subjects who have intact activation were used; 2) mean activation of 677 subjects was used as common target for all subjects, all 949 subjects were used here.
#### Individualized specific target (677 subjects in all)
##### FA matrices
Each subject's activation was used as his/her specific target. Specially, we z-scored each subject's activation here to remove the impact of individual difference of activation, because Jeni's study demonstrated that the energy has a close relationship with the distance from initial state to target state. 
1. EnergyCal_FA_All0Ini_ActivaIndiviZScoreTarget.m: 
   <br>&emsp; ```Initial state: all 0 in whole brain; Target state: each subject's z-scored activation as his/her own specific target```
   <br>&emsp; ```Finally, a 677*233 energy matrix was created, representing the energy placed on each region for each subject to transition from initial state to target state.```
2. EnergyCal_FA_All0Ini_ActivaIndiviZScoreTarget_VaryRho.m: 
   <br>&emsp; ```Initial: all 0 in whole brain; Target: each subject's specific z-scored activation; Rho: 0.1, 0.2, 0.5, 0.8, 2, 5, 8, 10; the parameters range followed Jenny's paper.```
3. EnergyCal_FA_All0Ini_ActivaIndiviZScoreTarget_VaryT.m: 
   <br>&emsp; ```Initial: all 0 in whole brain; Target: each subject's specific z-scored activation; T: 0.1, 0.2, 0.5, 0.8, 2, 5, 8, 10; the parameters range followed Jenny's paper.```
##### volume corrected SC matrices
1. EnergyCal_volNormSC_All0Ini_ActivaIndiviZScoreTarget.m: 
   <br>&emsp; ```Initial state: all 0 in whole brain; Target state: each subject's z-scored activation as his/her own specific target```
   <br>&emsp; ```Calculating the energy of all 677 subjects. Finally, a 677*233 energy matrix was created.```
#### Common target (949 subjects in all)
##### FA matrices
1. EnergyCal_FA_All0Ini_ActivationTarget.m: 
   <br>&emsp; ```Initial state: all 0 in whole brain; Target state: mean activation of all 677 subjects who have intact activation in all 233 regions```
   <br>&emsp; ```Finally, a 949*233 energy was created.```
2. EnergyCal_FA_All0Ini_ActivationTarget_VaryRho.m: 
   <br>&emsp; ```Initial: all 0 in whole brain; Target: mean activation of all 677 subjects; Rho: 0.1, 0.2, 0.5, 0.8, 2, 5, 8, 10.```
3. EnergyCal_FA_All0Ini_ActivationTarget_VaryT.m: 
   <br>&emsp; ```Initial: all 0 in whole brain; Target: mean activation of all 677 subjects; T: 0.1, 0.2, 0.5, 0.8, 2, 5, 8, 10.```
4. EnergyCal_FA_All0Ini_FP1Target.m: 
   <br>&emsp; ```Initial: all 0 in whole brain; Target: Frontal-parietal system 1, other systems as 0.```
   <br>&emsp; ```Frontal-parietal system was defined by Yeo-system. This is an ideal situation of executive system activation.```
5. EnergyCal_FA_All0Ini_Visual1Target.m: 
   <br>&emsp; ```Initial: all 0 in whole brain; Target: Visual system 1, other systems as 0.``` 
   <br>&emsp; ```Visual system was defined by Yeo-system. Visual system does not develop much in the range of 8-22 years (Graham, 2017, Current Biology), so the age effect should not be so significant compared to that when the FP 1 was used as target state.

### 5th_Extract_Behavior.R: 
Extract behavior data (e.g., Demographics, cognition and psychopathology scores) according to the order of subjects' matrices in 2th step. 

### 6th_Extract_WholeBrainStrength.m
We regressed the whole brain connection strength (i.e., the sum of all connection values) in all the statistical analysis. Here, we extract the whole brain connection strength for FA and volume corrected SC matrices, respectively. 

### 7th_Energy_Effects_IndividualTarget.R
All the statistical analysis in the paper. Generalized additive model, which assesses a penalty with increasing nonlinearity to avoid overfitting the data, was used for statistics, because age effect is non-linear.
#### Individualized specific target (677 subjects in all)
##### FA matrices
1. Visualize the energy for each Yeo system 
<br>&emsp; ```We expect the frontal parietal system, which is responsible for executive control, will present high control energy```
2. Correlation between energy and activation across subjects at nodal level 
3. Correlation between energy and distance (i.e., the sum of the distance between current state and target state across the time)
4. Age effect of the nodal average energy, and Yeo system average energy across all subjects
<br>&emsp; ```As 8-22 ages is characterized rapid development of executive control, we expect the control energy needed for the transition will decrease with development. ```
5. Cognition effect of whole brain average energy (Accuracy metrics: overall accuracy, F1ExecCompResAccuracy, F3MemoryAccuracy) and nodal energy (Accuracy metrics: overall accuracy, F1ExecCompResAccuracy) at nodal and Yeo-system levels
<br>&emsp; ```We expect subjects with better executive abilities need less energy to arrive the target state (i.e., executive control activation sate)```
<br>&emsp; ```One subjects did not have cognition scores, so only 676 subjects here.```
6. Psychopathology effect (e.g., Psychosis corrtraits SR)
##### Volume corrected SC matrices (Validate the age, cognition and psychopathology effects of FA matrices)
7. Age effect of the nodal average energy, and Yeo system average energy across all subjects
8. Cognition effect of nodal average energy (Accuracy metrics: overall accuracy, F1ExecCompResAccuracy, F3MemoryAccuracy) and nodal energy (Accuracy metrics: overall accuracy, F1ExecCompResAccuracy) across all subjects
9. Psychopathology effect (e.g., Psychosis corrtraits SR)

#### 8th_Energy_Effects_MeanTarget.R
Here, we analyzed the age effect of energy with mean activation as target state. Because all subjects use the same target rather than their specific activation, so we used all 949 subjects here. 
1. Visualize the energy for each Yeo system 
<br>&emsp; ```We expect the frontal parietal system, which is responsible for executive control, will present high control energy```
2. Correlation between energy and distance (i.e., the sum of the distance between current state and target state across the time)
3. Age effect of the nodal average energy, and Yeo system average energy across all subjects
<br>&emsp; ```As 8-22 ages is characterized rapid development of executive control, we expect the control energy, especially for frontalparietal system, needed for the transition will decrease with development. ```
4. Age effect with an ideal executive control activation state (frontalparietal system as 1, others systems as 0, the systems were defined using Yeo 7 systems altas)
<br>&emsp; ```We expect there will be a pretty significant negative age effect at this situation.```
5. Specificity of age effect (look at if there is age effect on whole brain average energy if using visual 1 as target state)
<br>&emsp; ```According to Graham et al., 2017, visual system does not develop much during 8-22 years. So, we expect there is no significant age effect on energy needed to transition to visual system activation.```

### 9th_Vary_Rho_T_IndividualTarget.R 
For the situation with individual specific activation as target state, we vary rho and T parameters to see whether the age effects still exist. The range of both rho and T is [0.1 0.2 0.5 0.8 1 2 5 8 10].

### 9th_Vary_Rho_T_MeanTarget.R
For the situation with mean activation as target state, we vary rho and T parameters to see whether the age effects still exist. The range of both rho and T is [0.1 0.2 0.5 0.8 1 2 5 8 10].

## Note:
g_ls.m is a funtion that will be used in the Maltab scripts here. PSOM (http://psom.simexp-lab.org/) is used for parallelization when calculating all subjects' energy metrics. I recommend to set path /data/jux/BBL/projects/pncControlEnergy/scripts/MatlabToolbox/PANDA_1.3.1_64. g_ls.m and PSOM are included in this folder.