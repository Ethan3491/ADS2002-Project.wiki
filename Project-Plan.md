TASKS TO COMPLETE BY NEXT WEEK:
- Ethan: Use Densenet to produce a model 
- Denisha: Use Resnet50 to produce a model 
- Russel: Create a masking process so that our models can better "see" the catheter
- Xiang: Use just the coordinates of the catheters to create a model
- Kane: ?
- Pasha: Use VGG to produce a model

IMPORTANT NOTES:
- Use only images that have a SINGLE catheter present 
- If we get great models and still have more time, maybe start to use images with multiple catheters

**PROJECT PLAN**

EDA:
- <s>Distribution of tube types</s>
- <s>Distribution of tube configurations<s>
- <s>Distribution of patients with multiple tubes (Perhaps heatmap)<s>
- <s>Distribution of patients by number of images per patient</s>
- <s>Investigation into above distribution: Which patient has the most images? Average number of images per patient?</s>
- <s>Correlation between image quantity and total number of tubes per patient [Dropped]</s>
- <s>Investigate potential information disparity between images of the same patient. New tubes?</s>
- <s>groupings of Normal - Abnormal - Borderline based on binary combinations for all tube types</s>
- <s>Investigation of the dropping of variables: [NGT incompletely imaged, Swan Ganz catheter present], how much data will be lost?<s>

Identifying images as CVC, ETT or NGT:
- Use various models
- Compare accuracy, precision, etc.
- Fine tune parameters and compare again

Identifying CVC images as correctly or incorrectly placed:
- Use various models
- Compare accuracy, precision, etc.
- Fine tune parameters and compare again

***
