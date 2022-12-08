# Localize the crack with bounding boxes

## Label the dataset with Azure ML Studio
The dataset used in this project is not labeld with bounding boxes. Therefore we have to do it ourself. A nice tool to label a lot of data is the Azure ML Studio. After you labeld some images manually it trys to build a model an prelabel the images. This works pretty good, so you only have to do a small part.
This is the dashboard of the studio where you can see the dataset and your labeling progress.
![image](https://user-images.githubusercontent.com/62209150/206389060-9f934435-7f23-4f4d-a8fc-07ccd5c86a7a.png)

![image](https://user-images.githubusercontent.com/62209150/206389357-8b72ecfe-3022-4aa0-aff1-41bcff0bfb4a.png)
As you can see the image is prelabeld by Azure ML. It is possible to download and/or deploy the model used for prelabeling. This step requires knowledge of the AzureML CLI and Azure byitself.
To be continued ...

