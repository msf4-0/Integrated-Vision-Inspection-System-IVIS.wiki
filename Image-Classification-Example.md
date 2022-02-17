## Login
1. Launch up the application and log in.
## Project Creation
1. Create a new project by filling in all the required info and select datasets.
2. If a dataset is not available, select the option create dataset/upload labelled dataset.
3. If create dataset is selected, the dataset will require manual labelling later.
4. If upload labelled dataset is selected, either a labelled dataset can be uploaded or unlabeled dataset can be labelled automatically by the app.

![image](https://user-images.githubusercontent.com/99409981/154382770-d0d397f4-d620-4631-9bef-8e5d49d44a18.png)

## Dataset Creation/Labelling
### Dataset Creation
1. Select create dataset.
2. Select webcam for capturing images, select either webcam or IP cameras and start the camera.
3. Click start capturing and navigate to the file directory shown in the app to locate the images.

![image](https://user-images.githubusercontent.com/99409981/154384474-f99e8bad-2080-4ef7-8ca1-fde7116749c2.png)

4. Next, select file upload and upload the zipped images and give the dataset a name.

### Upload Labelled Dataset 
1. To upload a labelled dataset, zip the images with its labels and upload into the app.
2. To use the app to perform multiple labels, upload in a file format like shown here 
[File](https://github.com/msf4-0/Integrated-Vision-Inspection-System-IVIS/files/8084833/Nothing.zip).
3. By uploading this format, the app will label all the images with the folder name.

## Labelling
1. This section can be skipped if a labelled dataset was uploaded and selected.
2. If the uploaded dataset is unlabeled, proceed to this section and perform the labelling.
3. The app provides a ***Label-Studio*** app UI for labelling.
4. First, add in the label that is desired and press Enter.

![image](https://user-images.githubusercontent.com/99409981/154389403-2634e5eb-5474-4d02-bd7d-fbbc7f9adad0.png)

5. Save to update the labels.
6. Next, proceed to labelling all the desired data by selecting ***Start Labelling*** at the top of the page.

![image](https://user-images.githubusercontent.com/99409981/154389740-3fdd9485-e294-4ca3-9b36-dae98bb63169.png)

### Training
1. After dataset labelling, proceed to train a model.
2. Create a training session and select a pre-trained model or user-trained model.

![image](https://user-images.githubusercontent.com/99409981/154390705-d8c19955-04c0-4c12-a621-b4308d8aead1.png)

3. Once a model is selected, configure the training session by adjusting parameters such as epochs, optimizer, batch size, augmentations and etc.
4. Start the training and wait for it to finish.
5. Adjust the parameters and continue to training if necessary. ***(Beware: Be sure to allow at least one training to complete to allow the app to save the model for continue training)***

### Deployment
1. Select the desired model to deploy.
2. Select the desired media for deployment. (e.g. image, video, mqtt)
3. If necessary, it is also possible to upload a well train model in this section using the options at the sidebar. 

![image](https://user-images.githubusercontent.com/99409981/154391554-7c2e98f7-ebe6-4dde-9e6d-c4ab8194e91c.png)







