Welcome to the Realtime Sri Lanka Weevil Detection Using TensorFlow wiki!

The Sri Lanka Weevil has caused extensive damage to our citrus trees at home. Pesticides have provided marginal improvements, but they have not been able to control the pest. 

Proposal: Using object recognition running on a mobile device to spot these hard to find pests on dense trees or bushes, then using a vacuum or electric fly swatter to neutralize the pests.


> The Sri Lankan weevil was first detected in 2000. By May, 2006 it was found in 12 counties in Florida. Michael Thomas of the Florida Division of Plant Industry has obtained data from field agents identifying this weevil in an additional 13 counties since May of 2006. It has not been determined how the Sri Lankan weevil arrived in south Florida.

> The Sri Lankan weevil has a wide host range of over 150 plant species including native, ornamental, vegetable and fruit species. 

> Leaf-feeding adults damage the foliage of ornamental plants, fruit trees, and vegetables, whereas the larvae injure root systems. Due to its feeding habits, the Sri Lankan weevil could negatively affect subtropical and tropical fruit, ornamental, and vegetable industries here in Florida. The possible impact to the horticulture industry in nurseries, landscape services, and horticultural retailers could reach billions of dollars based on the value they generate in Florida (Kachatryan and Hodges 2012). 

> When adult weevils feed on leaves, they feed inward from the leaf margins (or edges), causing the typical leaf notching. There are some instances where the leaf material is almost completely defoliated, where the weevil has fed along the leaf veins. 

> Traditional methods of control include pesticides, many of which provide only limited management of this pest. Chemical control of the adults is difficult because of their ability to fly, hide, or feign death and drop to the ground. Chemical control of the eggs, larvae, and pupae is more difficult due to their location on or in the soil.

> Adult weevils can be removed from plants by vigorously shaking a branch over an open, inverted umbrella. The collected weevils can then be dumped into a container of soapy water.

http://entnemdept.ufl.edu/creatures/orn/sri_lankan_weevil.htm

## Example of Damage to Leaves
Can you spot the Weevil?

![](https://github.com/nabeelfkhan/Realtime-Sri-Lanka-Weevil-Detection-Using-TensorFlow/blob/master/images/IMG_0248.png?raw=true)


## Object Detection
![](https://github.com/nabeelfkhan/Realtime-Sri-Lanka-Weevil-Detection-Using-TensorFlow/blob/master/Detection%20Example.JPG?raw=true)

## Total Loss vs Time During Training
![](https://raw.githubusercontent.com/nabeelfkhan/Realtime-Sri-Lanka-Weevil-Detection-Using-TensorFlow/master/Total%20Loss%20vs%20Time.JPG)

The total loss hovers just above 1 because I only used a fraction of the sample set for training this model. Using all images provided in the repository should result in much better performance. 

I used LabelImg to annotate the images, converted the xml files to csv, then created the tf record files to train the model.

I did not include checkpoints after step 1844 because the loss started to increase due to the limited sample set.


To do:
* Port model to Android and test on mobile device
* Retrain model using full image set

