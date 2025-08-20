TASKS TO COMPLETE BY NEXT WEEK:
* Xiang: Complete EDA
* Ethan Investigate how a model can identify catheters using the annotation coordinates
* Denisha: Research into CNNs and experiment using them + Build background knowledge on types of catheters and their purpose: ETT, NGT, CVC
* Pasha: Build background knowledge on types of catheters and their purpose: ETT, NGT, CVC
* Russel: Complete EDA
* Kane: Research into neural networks


IMPORTANT REMINDERS:
- AI is allowed but must acknowledge its use
- train dataset has 30083 rows of data, which matches with the 30083 images in the train folder (a patient could have multiple images)
- train_annotations has only 17999 rows of data, some of which belong to the same image (since some images require several annotations)
- The train_annotations dataset should be used first
- The train dataset should only be used to further our model once we have a decent performing model for the train_annotations dataset

THINGS TO RESEARCH INTO:
- Convolutional neural networks are pivotal in classification problems like these
- Google colab might have tutorials on deep learning and neural networks
- We should use either pytorch, or tensor flow with its in-built module keras. Apparently tensor flow and keras makes for simpler code.
- Research other neural networks that have been used for similar projects before, e.g. ResNet. The model coefficients can be used as the starting point for our model. The tf.keras.applications module has pre-trained ResNet models.

**PROJECT PLAN**

Data cleaning: 
- Ensure no missing data
- Remove data errors
- Brush over images to ensure there are no empty of corrupted images
- Unify types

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
- Create a python based method to call an image by it's ID

Identifying type of catheter in each image:
- (list of things to do)

Identify if the catheter is placed correctly or incorrectly in each image (do this for the most common type of catheter):
- (list of things to do)





***
