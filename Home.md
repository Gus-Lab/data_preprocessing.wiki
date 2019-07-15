# Structural data

## Introduction

Data is stored on the server 57/data/structural_data/.These matrices' name consists of： subject_name + atlas + connectivity_value + connectivity_type + 'connectivity.mat'.  

**count**: number of tracks between two brain regions.  
**ncount**: number of tracks normalized by the median length.  
**mean_length**: the mean length of the tracks.  
**end**: counting fibers starting from region a and ending in region b.  
**pass**: counting fibers that passed the two regions. 

## Processing

HCP data was used a multi shell diffusion scheme, and b-values were 1000, 2000 and 2995 s/mm2. The inplane resolution was 1.25mm. The slice thickness was 1.25 mm.  

### 1.load data   

We used dsi_studio for preprocessing. Load the /preproc/subject_id_3T_Diffusion_preproc/subject_id/T1w/Diffusion/data.nii.gz  
`dsi_studio --action=src --source= data.nii.gz --output = /data.nii.src.gz`  
**Please download the latest dsi_studio to run the quality control step: QC1: SRC files Quality Control.**

### 2.reconstruction   

The diffusion data were reconstructed using generalized q-sampling imaging with a diffusion sampling length ratio of 1.25mm. Meanwhile, used ODFs by default.  
`dsi_studio --action=rec --source= data.nii.gz.src.gz --mask= nodif_brain_mask.nii.gz --method=4 --param0=1.25`  

### 3.fiber tracking   

In the fiber tracking step, fiber count was 100000, fiber turning angle threshold was 45, tracking step size was 0.25, smoothing value was 0.85, fiber length was between 0 to 300. Atlas was aal2, connectivity value was count, ncount and mean length and connectivity type was pass and end.  
`dsi_studio --action=trk --source= data.nii.gz.src.gz.odf8.f5.bal.012fy.rdi.gqi.1.25.fib.gz --thread_count=4 --fiber_count=1000000 --turning_angle=45 --step_size=0.25 --smoothing=0.85  --min_length=0 --max_length=300  --connectivity = aal2 --connectivity_value = mean_length, count, ncount --connectivity_type = pass, end --output = subjectName`  

# Functional data

## Introduction

Data is stored on the server 57/data/preproc/. There are five situations of each subjects. BOLD data is included in situation/Results/ROISignals_FunImgRSDCF/ROISignals_subject_id_TASK_RL.txt.  

**RS**: Rest.  
**EMOTION**: Match two facial expressions, or two shapes.  
**GAMBLING**: Guess the number on the card(1-9), guess if it's greater than 5. Win 1 dollar or loss 0.5 dollar.  
**LANGUAGE**: Story task: Listen 5-9 sentences from Aesop's Fables, then select the theme (2 choose 1). Math task: Auditory experiment, addition or subtraction(2 choose 1).  
**WM**: Working memory: 0-back task and 2-back task.

## Processing

Using SPM12 and DPARSF to preprocess.  

**Realign**: head motion correction.  
**Detrend**: remove the  constant, linear and quadratic trend from these functional images.  
**Regress out nuisance covariance**: remove the nuisance covariates by using friston 24 parameters nuisance regressors, including white matter signal and cerebrospinal fluid signal, polynomial trend is 2.  
**Normalization**: normalize with default mask.  
**Smooth**: use a Gaussian kernel with Full-width at Half Maximum (FWHM) equaling to 4 mm.  
**ALFF and fALFF**: inhibiting the energy of physiologically meaningless brain regions.  
**Filter**: 0.01-0.1Hz,reduce the influence of low-frequency drift and the high-frequency physiological noise.  

## DPABI with Functional data

![DPARSF](images/DPARSF.PNG)

# More about image processing

## Modify image resolution
Whole brain image can be also modified by using fsl, freesurfer and nilearn. However, here we recommend using dsi_studio, which can deal with partial image. follow these steps: 
1. click the Tools-> O4.View Images 
2. choose the image or altlas you want. 
3. In the menu bar, you can find the Resize-> Make Isotropic 
4. change the resolution you want.

## Making the altlas
It's very easy to make a new altas with dsi_studio. First, you should open a fib file. Then you can get the ROIs from the different altlas, delete the ROIs you don't want. Finally, click save all regions to save them to a nifti file. 

# Software link

## [DSI Studio](http://dsi-studio.labsolver.org/)

DSI Studio is an open-source diffusion MRI analysis tool that maps brain connections and correlates findings with neuropsychological disorders. It is a collective implementation of several methods, including DTI, QBI, DSI, generalized q-sampling imaging, q-space diffeomorphic reconstruction, diffusion MRI connectometry, and generalized deterministic fiber tracking. Please click [here](http://dsi-studio.labsolver.org/dsi-studio-download/compile-dsi-studio-on-windows-mac-linux) for installation help reference.

## [SPM](https://www.fil.ion.ucl.ac.uk/spm/software/spm12/)

Statistical Parametric Mapping refers to the construction and assessment of spatially extended statistical processes used to test hypotheses about functional imaging data. These ideas have been instantiated in software that is called SPM.

The SPM software package has been designed for the analysis of brain imaging data sequences. The sequences can be a series of images from different cohorts, or time-series from the same subject. The current release is designed for the analysis of fMRI, PET, SPECT, EEG and MEG.

## [DPABI](http://rfmri.org/dpabi)

A toolbox for Data Processing & Analysis for Brain Imaging

## [FSL](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/)

FSL is a comprehensive library of analysis tools for FMRI, MRI and DTI brain imaging data.

## [FreeSurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/Tutorials)

An open source software suite for processing and analyzing (human) brain MRI images.