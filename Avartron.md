# Avateering with Kinectron - Research 

**Tiri Kananuruk**

Continued working on Lisa Jamhoury’s work 

The goal is to get fuse/mixamo avatars working in three.js with Kinectron skeleton rigging

***1/29/18***

I followed this guy **Bruno Imbrizi** for importing an animation from [mixamo.com](http://mixamo.com/) and use it with Three.js. Using Autodesk MotionBuilder I can export it to BVH. It seems to work well

[*https://github.com/brunoimbrizi/tutorial-threejs-mixamo*](https://github.com/brunoimbrizi/tutorial-threejs-mixamo)

I still have the same problem of uploading FBX file to three.js. I downloaded FBXloader example from [*three.js*](https://threejs.org/examples/?q=fbx#webgl_loader_fbx)  I tried to open a FBX model from Mixamo, I got an error 

: External library inflated.min.js required

So I went to this link

[*https://github.com/imaya/zlib.js/*](https://github.com/imaya/zlib.js/)

Downloaded and try it. 

![](https://static.notion-static.com/d1be86de-aa10-483c-81d3-5a53cf2e452d/Screen_Shot_2018-01-29_at_3.11.51_PM.png)

I see something but still not correct rigging and it's because of the same problem of type of files. From [*Lisa's research*](https://github.com/kinectron/kinectron/wiki/Avateering-with-Kinectron) the model from Mixamo is a binary file and the example from Three.js is using Ascii file. So I used Blender to convert the file to Ascii

[*https://www.blender.org/*](https://www.blender.org/)

Then I still get an error said 

: Fbx version not supported file versions 6100

So I checked the example it says versions 7.3, So you have to download [*Autodesk MotionBuilder*](https://www.autodesk.com/products/motionbuilder/free-trial) and convert from binary to ASCII fixing the skeleton rigging. I downloaded the fix model from the example and try it. This program gave you 7.4 version of FBX file so I still got an error says

: Cannot read property split or undefined 

Means the FBX loader is good but it doesn't work for all FBX files

So the best solution so far is using the Blender to export FBX file from Mixamo to 

**motion capture BVH**

Then you have to start a new file and import the BVH file that you just created then you can see the animation.

![](https://static.notion-static.com/3ae1e172-df57-43ca-885b-1ead8a1dc1fc/Screen_Shot_2018-01-29_at_3.11.40_PM.png)

 Now you need to import obj mesh file and match with the BVH file 

![](https://static.notion-static.com/42fef25a-4836-4da8-9433-05a9fc00aaa1/Screen_Shot_2018-01-29_at_3.15.42_PM.png)

![](https://static.notion-static.com/41c55836-2dd6-413f-abfa-e5270e3d0bcb/Screen_Shot_2018-01-29_at_3.15.57_PM.png)

Useful link for fixing animation part

[*https://blender.stackexchange.com/questions/97415/how-to-define-the-rest-position-in-a-bvh-file-converted-from-an-fbx/97422*](https://blender.stackexchange.com/questions/97415/how-to-define-the-rest-position-in-a-bvh-file-converted-from-an-fbx/97422)

Another problem that I found is the skeleton is not correct position and it's always go back to the first frame position. So you have to readjust it and also you have to delete the times from the json file 

I followed Bruno Imbrizi's tutorial and downloaded the final model from him and try it. Now it works 

[*https://drive.google.com/file/d/1x27AwtaZnTVpLVvK8iaz-awsSE7Yy2w4/view?usp=sharing*](https://drive.google.com/file/d/1x27AwtaZnTVpLVvK8iaz-awsSE7Yy2w4/view?usp=sharing)

Link to code 

[*https://drive.google.com/drive/folders/19tAbvw4fJoYopKbu3UoxCF6rZlKTH0P-?usp=sharing*](https://drive.google.com/drive/folders/19tAbvw4fJoYopKbu3UoxCF6rZlKTH0P-?usp=sharing)

Next step:

research how to upload FBX file using a-frame 

rigging kinect skeleton joint to three.js

**Useful links**

- [https://forums.adobe.com/thread/2374710](https://forums.adobe.com/thread/2374710)
- [https://wiki.blender.org/index.php/User:Mont29/Foundation/FBX_File_Structure](https://wiki.blender.org/index.php/User:Mont29/Foundation/FBX_File_Structure)
- [https://research.cs.wisc.edu/graphics/Courses/cs-838-1999/Jeff/BVH.html](https://research.cs.wisc.edu/graphics/Courses/cs-838-1999/Jeff/BVH.html)