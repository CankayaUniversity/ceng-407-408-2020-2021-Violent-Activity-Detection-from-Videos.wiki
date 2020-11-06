# **A Review of the Action Recognition Literature Relating to Violent Detection**
Esin GÖKÇE, Özgün GÜLER, Arda Efe ŞEN 
(c1611022, c1611023, c1611053)@student.cankaya.edu.tr 
Department of Computer Engineering, Cankaya University Nov 5, 2020, Version 1.0

# Abstract

Action recognition is a sub-branch of Computer vision and it has been studied in many areas. Since the 1980s, many different applications have been studied on the study of human activities. However, while these human activities include simple actions such as walking and running, violence and aggressive movements have been relatively less studied. Besides, the difficulty of people distinguishing mass violence acts in surveillance systems poses a major problem today. In this regard, there is a general demand for the dehumanization of crowd violence and the establishment of automatic systems. This paper aims to examine acts of violence, articles trying to find solutions to the problem with different datasets and different methods.

Keywords: Action recognition, Computer vision, Violent detection, Deep learning, Violent detection from videos, Surveillance system, Recognition.

# 1. Introduction
Computer vision is trying to perform tasks or functions that a person can do visually in a computerized environment. It is the decision-making process based on digital images or video images in a way that the human can decide. Computer vision uses the methods of creating, processing, analyzing, and making meaning of the digital image to produce information numerically or symbolically on the image.

Recognition, on the other hand, is subordinate to the topics such as computer vision, image processing, machine learning, and deep learning, and after the images are taken, it is the determination of whether they contain an object, feature, or activity according to a certain problem.

There are many subheadings used in recognition. Some of them are as follows. Object identification. This technology is used for locating and recognizing objects in any video or image. Identity is the process of recognizing an object to be targeted by evaluating it according to its sample. Detection is based on scanning digital image videos for a specific condition, generally calculated by different machine learning algorithms. Content-based Image Retrieval is the process of recognizing and finding all images with a certain content in a large
 
image data. Pose Estimation is the estimation of the target object's position, direction, and condition according to the image taken from the camera. Facial recognition is a technology that can identify and verify the person in digital environments. Shape recognition technology is the automatic recognition of patterns and regularities in data. Another issue that needs to be addressed concerning recognition examples is action recognition. Action recognition is more concerned with motion estimation in which an image sequence is processed. Some of the methods involved in this are Visual odometry, Tracking, and Optical Flow. Visual odometry is the camera's 3D rotation and rotation from a sequence of images produced by the camera. In the field of computer vision, Visual odometry means predicting the movement of a camera according to a solid scene. Tracking is usually the process of tracking the movements of a smaller point of interest or set of objects in the image sequence. These can be vehicles, people, or other assets. Tracking systems are widely preferred in areas such as security and surveillance. The Optical Flow is used to determine how the point moves relative to the image plane for each point in the image. It is used for many areas such as object and action extraction.

# 2. Common Findings 

Considering the articles reviewed and referenced, although the methods used in detecting violent videos are mostly similar, it has been observed that this is aimed in all studies, as machine learning is a method that is open to and needs improvement. The number of studies available on the detection of violence in the videos we are working on is limited, and the methods used are currently limited, but it is an area that shows improvement. First of all, the most important factor in machine learning is the dataset. Collecting a data set requires a difficult and lengthy process, however, the dataset used must also be a clean and usable dataset. Therefore, as we have observed in the referenced articles, the datasets used are those that have already been revealed, sorted, and cleaned. For example, in addition to data sets such as Hockey and Movies, Medieval datasets are one of the most preferred datasets. In addition to these, studies using their datasets were also observed. However, we should point out that the excess data and the cleanness of the data are more successful in testing the accuracy of the algorithms used. It was observed that common datasets were used in the articles reviewed.

Second, when the methods used are examined, the main purpose is to classify data. It has been observed that the classification of violent videos that we want to study as violent or non-violent in the referenced literature is a point where machine learning algorithms are widely used. While SVM and MoSIFT approaches are common in classification, it has been observed that CNN is widely used in deep learning algorithms. In addition to these, the use of a temporal segment network has also been observed for violence detection. As a result, it has been seen that the priority is to go to classification algorithms in a dataset, and approaches to improve the accuracy and time effect of machine learning with these algorithms have been put forward.


# 3. Related Work

In this section, there are approximately 30 articles researches dependent and independent from each other. Each article is explained in summary form.

In this study of Febin et al., since Temporal Derivative provides a fast, but very low accuracy rate to optical Flow alone, SIFT (MoBSIFT), a graded intensity detection method based on motion boundary, was used in this project. In this method, the MoSIFT descriptor was developed in terms of both accuracy and complexity by adding motion limit histogram (MBH) and motion filtering algorithm. KTH, Weizmann, and IXMAS, which are popular data sets used in action recognition, were used. (Febin, Jayasree, & Joy, 2019)

In this study of Song et al., the three-dimensional Convolutional Neural Networks (3D ConvNet) method was used for action recognition, and a new scheme was prepared with preprocessing, making the 3D ConvNet method more effective. It was examined according to the video lengths and patterns. According to the experimental result, 99.62% in a hockey fight, 99.97% in movies, and 94.3% in crowd intensity. (Song, ve diğerleri, 2019)

Hockey fight: This dataset was collected by Bermejo et al.This dataset uses 1,000 images from the National Hockey League. Each image consists of an average of 2 seconds and 41 frames and is divided into two as no fight and no fight.

Movies: In this dataset, 200 videos are used and there is half rate fighting content.

Crowd violence: This dataset was collected by Hassner et al. in 2014. This dataset is used to classify crowded environments.

In this Project of Mahmoodi & Salajeghe, classification algorithms are based on detecting the severity. Histogram of the Optical flow Magnitude and Orientation (HOMO) method was used to improve the insufficiency of existing applications. In preprocessing, first, the gray tones of the entered data are distinguished, then the optical flow size and direction of each pixel are compared. According to the threshold values of the compared pixels, 6 binary indicators are classified using the Support Vector Machine method and MATLAB (Mahmoodi & Salajeghe, 2019).

Datasets used:

The Hockey Fight: 1000 images are used in this dataset. Each image is between 1.74 seconds and 2.06 seconds in length and consists of 41 frames.

In this article of Chen et al., aims to reduce the effects of violent scenes in movies on children, and it is divided into violent perception, action scene perception, and bloody frame perception. The movie was divided into scenes and Support Vector Machines were used for classification. Facial, blood, and movement information were distinctive features to identify scenes with violent content. In the experimental results, it was determined that the method was successful (Chen, Su, & Hsu, 2011).

In this article of Lloyd et al., it is mentioned that the human factor is insufficient to perceive acts of violence, and an automatic method that detects the content of violence with computer vision techniques is proposed. Since acts of violence are more common among the crowd, visual texture measurements were used to detect here. This approach varying according to dynamics is Violent Crowd Texture, reaching 0.98 and 0.91 ROC values for real-world and severe flow data, respectively. ROC (Reciever operating Characteristic). In this project, KTH and Weizmann datasets which are common in action recognition are used (Lloyd, Rosin, Marshall, & Moore, 2016).

In this study of Khan et al., which aims to detect some inappropriate content of violence and magic in the cartoons that children watch continuously, an application that filters certain frames of the video using image processing techniques is proposed. The dataset used to carry out the experiments is composed of approximately 100 videos, both violent and non-violent (Khan, Tahir, & Ahmed, 2018).

In this study of Mu et al., unlike previous violent scene perception studies, it was thought that acoustic or vocal cues could play an important role in detecting violent acts and this was focused on. After pre-processing the videos, it was observed that CNN gives better results than SVM by using CNN and SVM algorithms, one of the classification methods. MediaEval 2015 dataset is used in this study (Mu, Cao, & Jin, 2016).

In this article of Demarty et al., examines Hollywood scenes for the detection of violent content. It is aimed to minimize the impact of violence on children, which occurs in the majority of Hollywood movies. Medieval2013 dataset, which is widely used in this project, is used (Demarty, ve diğerleri, 2014).

In this article of Gu et al., a new model for perception of violence is proposed that detects the meanings between visual and auditory data from the same video. The neural networks method applied in this subject has been used to extract motion, sound, and image properties. Competitive results were obtained in the Violent Scene Detection 2015 (VSD) data set used in this study and the Violence Correspondence Detection dataset they created (Gu, Wu, & Wang, 2020).

In this study of Accattoli et al., it is aimed to reduce the rate of error in perception of violence with software that is smart compared to the human factor in video surveillance. To achieve this, a solution based on 3D Convolutional Neural Network has been proposed for detecting aggressive movements. Hockey Fight, Crowd Violence and Movie Violence datasets used in most of the other studies gave positive results (Accattoli, Sernani, Falcionelli, Mekuria, & Dragon, 2020).

In this article of Soliman et al., LSTM with VGG-16, which is a pre-trained model on ImageNet, is used. Also, RGB as a neural network for violent images in the video, a Real-Life Violence Situations (RLVS) dataset of 2000 videos was created to provide better results of the proposed model and to minimize the disadvantages of the previously used datasets. Other used datasets:

1) The Hockey Dataset: consist of 1000 videos divided into 500 violence and 500 non-violence videos

2) Movie Dataset: consists of 200 videos divided into 100 violence and 100 non-violence

videos.

3) Violent-Flow dataset: consists of 246 videos that contain crowd scenes of a fight between persons (Soliman, ve diğerleri, 2019).

In this project of Bernejo et al., MoSIFT, an extension of the SIFT image identifier, was used for video recognition. It extracts histograms of the directional gradients in the standard SIFT image. It has been used because it is more successful than others. Also, BOW was preferred. The bag of words method represents each video sequence as a histogram on a visual word. It has been observed that this method defines the content of violence in the fighting sequences 90%. KTH are datasets used to detect actions such as walking, running, INRIA IXMAS, CAVIAR, acts of violence. This project also utilized 100 video hockey datasets from the National Hockey League (NHL) (Bernejo, Deniz, Bueno, & Sukthankar, 2011).

In this study of Xu et al., MoSIFT algorithm is used. However, Kernel Density Estimation (KDE) was used to increase the percentage of success and it was aimed to distinguish the videos better. SVM was used with the Sparse coding method. The hockey and crowd violence dataset was used for this method, achieving nearly 94% success (Xu, Gong, Yang, Wu, & Yao, 2014).

In this study of Gao et al., OVIF based on horizontal and vertical directions has been used as action descriptors to address the problem of human action recognition. Violent flows were preferred to obtain to a high degree sampled points, and then they used these dense trajectories to calculate local descriptors for action recognition. Violent Flow can define the consistent movement of moving objects with optical flow histograms based on horizontal and vertical directions, which is a good feature for motion detection and tracking. It is a widely used method. Hockey fights and violent flow datasets were used among the datasets used. A success rate of 87% has been achieved in these datasets. (Gao, Liu, Sun, Wang, & Liu, 2016)

In this article of Sudhakaran & Lanz, aimed to classify violent content in videos by creating end-to-end trainable artificial neural networks. It was seen that better results were obtained by using fewer parameters. It is mentioned that they get better results than models trained using deep neural networks. Convolutional neural networks (CNN) and convolutional LSTM (ConvLSTM) methods are used for this. These methods have been tested on 3 main datasets, and among them, it has been observed that more efficient results are obtained compared to LSTM for hockey fight. (Sudhakaran & Lanz, 2017)

In this study of Zhou et al., the state-of-the-art Temporal Segment Network (TSN) is used for violent interaction detection, which can model long-range temporal structure throughout the entire video. Based on the TSN, a network called FightNet has been created for violent interaction detection. Also, for ConvNets model training, violent interaction videos were collected from datasets named Violent Interaction Data Set (VID). 1000 hockey video clips, 500 of which were violent, were used as a dataset. Besides, 200 video samples taken from the films were also included in the study. (Zhou, Ding, Luo, & Hou, 2017)

In this study of Kaya & Keçeli, the optical flows of the videos were calculated using the Lucas Kanade method. Then, a 2D template was created with overlapping optical flow sizes and methods. These templates are have provided to a pre-trained neural network CNN. Cubic Kernel Support has tested with Vector Machine and K-nearest classifiers in three different datasets using prediction and proposed methods. Crowded and non-crowded datasets were preferred. (Kaya & Keçeli)

In this project of Dai et al., a subset of the ImageNet class and the CNN neural network model was used, and the CNN framework was used to extract the motion optical properties in static frames. It was advanced with Long Short Term Memory models. SVM is used as a classifier. (Dai, ve diğerleri, 2015)

This study of Zajdel et al., aimed to detect violent behavior in public places with audio and video. For this, violent scenarios were carried out with the actors at a train station. With the Dynamic Bayesian Network, visual and audio events were combined and a collective aggression indicator was produced. Violence videos containing 13 sounds were used as a dataset. (Zajdel, Krijnders, Andringa, & Gavrila, 2007)

In this project of Lin & Wang, sound and image are classified separately and, it aimed to improve the detection of violence. It has been evaluated in two parts as audio and video view. The audio which violent or non-violent and, the image part is classified according to a model that combines the violent event as motion, flame, explosion, and blood. pLSA was used for sound intensity evaluation, macroblock (MB) classification was used for image evaluation. 5 films containing violence were used as a dataset. (Lin & Wang, 2009)

In this article of Bilinski & Bremond, a study has been conducted to reveal and specify violence on surveillance videos. The purpose of determining the existence and time of violence. In this study, the IFV approach is proposed, which can be represented using both local features and spatial-temporal positions. In addition to the Improved Fisher Vectors approach, the popular sliding window approach is emphasized, and with this approach, Improved Fısher Vectors are reformulated. The summed-area table data structure is used to reveal the approach in a shorter time. As a result of the study, it is observed that with the improvements made, it becomes more accurate and faster to define violence. (Bilinski & Bremond, 2016)

In this article of Acar et al., study was conducted on violent videos, and modeling of time efficiency and concepts was emphasized. Widely accepted approaches used in detecting violent parts of video content to model a single concept lean on auditory or visual features in the feature area. However, if this modeling is not placed compactly in the feature area, it cannot provide a fidelity representation of violence in terms of audio-visual features. This article proposes to model violence through multiple (sub) concepts using audio-visual features (MFCC based audio and advanced motion features) to address this shortcoming. The study, which started with a rough-level analysis, tries to reveal it with time-efficient sound features to overcome the heavy calculations caused by motion characteristics and continues with an analysis with more advanced features when needed. (Acar, Hopfgartner, & Albayrak, 2016)

In this study of Giannakopoulos et al., aimed to reveal the violent scenes in movies with a multi-step approach using fusion methodologies. Automated audio and visual processing and analysis are performed to predict probabilistic measures first on a dataset of 10 films. then, with a meta classification architecture that combines audiovisual information, it is desired to be classified as violent or non-violent. (Giannakopoulos, Makris, Kosmopoulos, Perantonis, & Theodoridis, 2010)

In this study of Giannakopoulos et al., the problem of perception of violence is discussed by using some popular frame-level sound properties from the time and frequency domain in the audio data. Support Vector Machine classifier that decides according to violence is fed as input with some of the calculated feature statistics. The results obtained according to this study reveal the feasibility of the approach and better performance can be observed. (Giannakopoulos, Kosmopoulos, Aristidou, & Theodoridis, 2006)

