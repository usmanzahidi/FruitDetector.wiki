<img src="https://github.com/usmanzahidi/FruitDetector/blob/bdbb8dd3ad0c3653e78853b1774a04d6839e9813/data/figure/logo.png" alt="drawing" width="150"/> Lincoln’s Agri-OpenCore Fruit Dataset  <img src="https://github.com/usmanzahidi/FruitDetector/blob/main/data/figure/innovate_logo.png" alt="drawing" width="150"/>
===================================
[Usman A. Zahidi](https://staff.lincoln.ac.uk/13ef189a-a2cc-43f0-8cec-fa55b4435cd2), [Abdurrahman Yilmaz](https://karo.super.site/), [Ibrahim Hroob](https://karo.super.site/), [Grzegorz Cielniak](https://staff.lincoln.ac.uk/gcielniak)

Lincoln Centre for Autonomous Systems
University of Lincoln, UK</div>
[![Foo](https://github.com/usmanzahidi/FruitDetector/blob/main/data/figure/download.png)](https://lcas.lincoln.ac.uk/nextcloud/index.php/apps/files/?dir=/shared/L-CAS/Agri-OpenCore/fruit_detector/Datasets&fileid=6543444)
<img src="https://github.com/usmanzahidi/FruitDetector/blob/main/data/figure/download.png" alt="drawing" width="150"/>  
(https://lcas.lincoln.ac.uk/nextcloud/index.php/apps/files/?dir=/shared/L-CAS/Agri-OpenCore/fruit_detector/Datasets&fileid=6543444) <img src="https://github.com/usmanzahidi/FruitDetector/blob/main/data/figure/code.png" alt="drawing" width="225"/> (https://github.com/LCAS/fruit_detector/tree/main/src/aoc_fruit_detector) <img src="https://github.com/usmanzahidi/FruitDetector/blob/main/data/figure/contact.png" alt="drawing" width="150"/>  
(mailto:gcielniak@lincoln.ac.uk)


[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/opyMHjnkTxs/0.jpg)](https://www.youtube.com/watch?v=opyMHjnkTxs)

Data preview: Video showing detection of fruits and classification based on ripeness.
-----------------------------------------------------------------------

![strawberry annotation and prediction](https://github.com/usmanzahidi/FruitDetector/blob/bdbb8dd3ad0c3653e78853b1774a04d6839e9813/data/figure/strawberry_annotation_prediction_new.png)

Figure Original Image (Col 1), Annotated Image (Col 2, row 1), Predicted Image (Col 2, row 2)
----------------------------------------------------------------------------------------------------

### The dataset

This dataset contains strawberry images of two varieties, Driscoll's Katrina (variety A) and Driscoll's Zara (variety B), taken  three individuals of each. A total of 380 images are annotated with class  labels for fruit. Each strawberry is labelled as fruit irrespective of it's ripeness stage.The image and annotation attributes are given in Table 1.
|**Attributes**  |  **Value** |
|--|--|
|Camera Name  |Framos  |
|Camera Type  |RGB-D  |
|Spatial Resolution  |1280x720 (359) / 640x480 (20)  |
|Sample Size (ALL, TRAIN, TEST, VAL)   |(380,247,97,37)   |
|Illuminant  |Day light  |
|Instances (ALL, TRAIN, TEST, VAL)  |(11456,7890,2088,1478)  |
  

### Methodology

A model is trained by Detectron2 Mask-RCNN from the annotations, a base model of Imagenet data trained on COCO Mask-RCNN was used on which futher training was performed on top of it. The SGD optimizer is employed for training with 60000 iterations. The distribution of train, test and validation datasets is given in Table 1. The augmentation parameter associated with training are a.Random crop b. Random Flip c. Random brightness within a given range d. Random contrast within a given range.  

  

### Performance Evaluation  

The average preciision (AP)  at different IoU intervals are given in Table 2.  

|**Model**  |  **Category** |**AP (IoU=0.50:0.95)**|**AP50 (IoU=0.50)**|**AP75 (IoU=0.75)**
|--|--|--|--|--|
|Strawberry **Fruit**  |Fruit  |35.04|51.88|39.14|
|Strawberry **Ripeness**  |Ripe & Unripe  |32.63|52.49|35.77|
|Strawberry **Ripeness**  |Ripe  |26.35|\-|\-|
|Strawberry **Ripeness**  |Unripe  |38.91|\-|\-|
   
---
It is a living document, and we continuously update it with the latest information. If you have any questions or feedback, please don't hesitate to contact us. This work is supported by the Innovate UK grant for Agri-OpenCore project.
