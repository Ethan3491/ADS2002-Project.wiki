TASKS TO COMPLETE BY NEXT WEEK:
- Ethan: Use Lenet5 to produce a model that can identify catheters in images
- Denisha: Use Resnet50 to produce a model that can identify catheters in images
- Russel:
- Xiang:
- Kane:
- Pasha:

**PROJECT PLAN**

EDA:
- <s>Distribution of tube types</s>
- <s>Distribution of tube configurations<s>
- <s>Distribution of patients with multiple tubes (Perhaps heatmap)<s>
- <s>Distribution of patients by number of images per patient</s>
- <s>Investigation into above distribution: Which patient has the most images? Average number of images per patient?</s>
- Correlation between image quantity and total number of tubes per patient [Dropped]
- <s>Investigate potential information disparity between images of the same patient. New tubes?</s>
- <s>groupings of Normal - Abnormal - Borderline based on binary combinations for all tube types</s>
- Investigation of the dropping of variables: [NGT incompletely imaged, Swan Ganz catheter present], how much data will be lost?

Data processing:
- <s>Create a python based method to call an image by it's ID

Identifying type of catheter in each image:
- Use CNNs, tesnor flow and keras
- Steps are to first load a pre-trained model, remove the final classification layer, add our own final classification layer and try to minimise a loss function. This loss function is usually "cross-entropy"

Identify if the catheter is placed correctly or incorrectly in each image (do this for the most common type of catheter):
- (list of things to do)





***
