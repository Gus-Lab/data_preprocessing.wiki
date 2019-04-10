# structural data
HCP data was used a multi shell diffusion scheme, and b-values were 1000, 2000 and 2995 s/mm2. The inplane resolution was 1.25mm. The slice thickness was 1.25 mm.  
###  1.load data
We used dsi_studio for preprocessing.  
`dsi_studio --action=src --source= data.nii.gz --output = /data.nii.src.gz`  
### 2.reconstruction
The diffusion data were reconstructed using generalized q-sampling imaging with a diffusion sampling length ratio of 1.25mm. Meanwhile, used ODFs by default.  
`dsi_studio --action=rec --source= data.nii.gz.src.gz --mask= nodif_brain_mask.nii.gz --method=4 --param0=1.25`  
### 3.fiber tracking
In the fiber tracking step, fiber count was 100000, fiber turning angle threshold was 45, tracking step size was 0.25, smoothing value was 0.85, fiber length was between 0 to 300. Atlas was aal2, connectivity value was count, ncount and mean length and connectivity type was pass and end.  
`dsi_studio --action=trk --source= data.nii.gz.src.gz.odf8.f5.bal.012fy.rdi.gqi.1.25.fib.gz --thread_count=4 --fiber_count=1000000 --turning_angle=45 --step_size=0.25 --smoothing=0.85  --min_length=0 --max_length=300  --connectivity = aal2 --connectivity_value = mean_length, count, ncount --connectivity_type = pass, end --output = subjectName`  
