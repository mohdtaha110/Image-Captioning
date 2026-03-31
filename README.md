### Image Captioning

Download the dataset used: https://www.kaggle.com/dataset/e1cd22253a9b23b073794872bf565648ddbe4f17e7fa9e74766ad3707141adeb
Then set images folder, captions.txt inside a folder flickr8k.

Run train.py to start training the model/

model.py: creating the encoderCNN, decoderRNN and hooking them togethor

get_loader.py: Loading the data and creating vocabulary

utils.py: Load model, save model, printing few test cases downloaded online