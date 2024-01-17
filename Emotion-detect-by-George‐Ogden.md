The emotion detection that we using was created by [George Ogden](https://github.com/George-Ogden)
It consists of 2 pre-train model 
 1. Yolo-V7 model trains on the WIDER FACE dataset, Its job is to detect the face from the following picture or video frame.
 2. RepVGG model trains on the AffectNet dataset, Its job is to classify the given face to its corresponding emotion.

The model has high accuracy and can achieve the task of classifying emotion from faces into 8 different emotions.
 * anger
 * contempt
 * disgust
 * fear
 * happy
 * neutral
 * sad
 * surprise

<img src="https://github.com/CrackupKU/DetectEmotion/blob/main/visualize/Neutral_Output.jpg" width="800" height="550" />

  


The reason we did not try to implement our model is that the task of detecting and classifying needs a huge amount of data. 
WIDER FACE and AffectNet datasets each contain more than 300k of data, and to access this data we need specific requests. 

Read more on the George-Ogden repository [here](https://github.com/George-Ogden/emotion)

