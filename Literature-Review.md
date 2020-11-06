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





