IMPORTANT REMINDERS:
- Use train and train_annotations dataset
- The train_annotations dataset should be used first
- The train dataset should only be used to further our model once we have a decent performing model for the train_annotations dataset
- AI is allowed but must acknowledge its use

THINGS TO RESEARCH INTO:
- Convolutional neural networks will be very useful
- Google colab might have tutorials on deep learning and neural networks
- Google colab has tensor flow and pytorch libraries which are both useful. There is also something called keras which is available through both libraries I think.
- Research other neural networks that have been used for similar projects before, e.g. resnet. The model coefficients can be used as the starting point for our model.

**PROJECT PLAN**

Data cleaning: 
- Ensure no missing data
- Remove data errors
- Brush over images to ensure there are no empty of corrupted images
- Unify types

EDA:
- Distribution of tube types
- Distribution of tube configurations
- Distribution of patients with multiple tubes (Perhaps heatmap)
- Distribution of patients by number of images per patient
- Investigation into above distribution: Which patient has the most images? Average number of images per patient?
- Correlation between image quantity and total number of tubes per patient
- Investigate potential information disparity between images of the same patient. New tubes? 

Data processing:
- Create a python based method to call an image by it's ID

Identifying type of catheter in each image:
- (list of things to do)

Identify if the catheter is placed correctly or incorrectly in each image (do this for the most common type of catheter):
- (list of things to do)




