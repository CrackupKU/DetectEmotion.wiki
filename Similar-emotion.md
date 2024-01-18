From Aj. Thanawin advice, 
we want to figure out if there are similar emotions that the emotion detection sees it similar or have a hard time classifying them. 
We have created 8 different pictures each containing 9 faces on the same emotion, as a benchmark to find the similar emotion. 
<img src="https://github.com/CrackupKU/DetectEmotion/blob/main/visualize/benchmark.png" width="640" height="360" />

Next, we run the model on the benchmark and plot on the confusion matrix.     
<img src="https://github.com/CrackupKU/DetectEmotion/blob/main/visualize/confusion_matrix.png" width="400" height="450" />


The results show high accuracy on the main class such as happy sad anger neutral while sub-class like contempt, disgust, surprise, fear have less accuracy.

We also made circle interface for showing nearest emotion among all of the emotions.
<img src="https://github.com/CrackupKU/DetectEmotion/blob/main/visualize/circle_interface.png" width="400" height="450" />


