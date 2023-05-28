## Modelling
First things first is making our model. We'll be using **[Blockbench](https://www.blockbench.net/)**, and the **[GeckoLib animation plugin](https://www.blockbench.net/plugins/animation_utils)** for it.<br>
We make a new Geckolib Animated Model, and change it's Geckolib Properites to Armor.

![](https://i.imgur.com/4QokEMb.png)<br><br>
This will give us a template to work with, as well as the necessary parent bones for us to work on.<br>
Some important things to note about creating your models:<br>
* While you can delete the "dontTouch" cubes if you really don't want the reference, the existing bones must remain otherwise the model will not function. i.e. bipedHead, armorHead, bipedBody, armorBody etc.<br>
* A good practice, especially if you wish to animate parts of your model, is to make sure all your cubes are at least within their own bone child under the relevant armor bone. If you only animate the armor bone, the animation will not be applied in game.

![](https://i.imgur.com/HrVAmBl.png)