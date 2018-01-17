The Goal:
* The goal is to get fuse/mixamo avatars working in three.js with Kinectron rigging. 

Where things are at (as of 1/15/2018): 

* I tried a lot of different angles with pretty limited success. There are two main issues:
1. As of last year the fuse FBX would not work in three.js becuase the binary FBX was not supported. So I was working with the DAE/collada out of Fuse/Mixamo.  
2. The Kinect skeleton doesn’t match with the Fuse skeleton. So, some translation needs to be done. In order to do this, we need to understand the kinematics of both the Kinect data and the avatar. 

Next Steps: 

* Look back at using fbx from Mixamo. This was originally off the table because the FBX binary format (which Mixamo uses) wasn’t yet supported by three.js. There has been a lot of forward movement on this, though, so it would be helpful to look through [this thread](https://github.com/mrdoob/three.js/issues/9860) and see how far along it is currently.
* Take a look back at avateering with joint positions. I’ve tried this in the past, but [this article](https://blogs.windows.com/buildingapps/2017/04/18/building-telepresence-app-hololens-kinect/#oUYUdZPH2YAEtJiB.97) may have some helpful info that I didn't have in the past.

Helpful Links: 

* Here are [some notes](https://www.evernote.com/shard/s287/sh/fc32f6a1-65a9-4957-89e2-971faf22f4b2/3bb3648f02806a7f) I made about rigging a while back  
* [Kinect Joint Orientation and Hierarcy](https://msdn.microsoft.com/en-us/library/hh973073.aspx)
* [Kinect SDK Documentation for joint orientation structure](https://msdn.microsoft.com/en-us/library/microsoft.kinect.kinect.jointorientation.aspx)
* [Understanding Kinect Coordinate Mapping by Vangos Pterneas](https://pterneas.com/2014/05/06/understanding-kinect-coordinate-mapping/)
* [Microsoft Avateering C# Sample](https://msdn.microsoft.com/en-us/library/jj131041.aspx)
* [Explanation of Homogeneous Coordinates](https://andrewharvey4.wordpress.com/2008/09/29/xyzw-in-opengldirect3d-homogeneous-coordinates/)
* [Stack overflow homogeneous coords](https://stackoverflow.com/questions/2422750/in-opengl-vertex-shaders-what-is-w-and-why-do-i-divide-by-it)
* [Kinect skeleton fundamentals video](https://channel9.msdn.com/Series/KinectSDKQuickstarts/Skeletal-Tracking-Fundamentals#time=1m24s)
* [Node Kinect joint translator](https://github.com/lisajamhoury/Kinect-Joint-Translate)
* [Video of the Laura Chen cat example for 2D live rigging](https://vimeo.com/205065634)
* [The Best I was able to do last year](https://vimeo.com/212533357)
* [Rigging branch commits](https://github.com/kinectron/kinectron/commits/rigging)

Additional Random Notes and Links from My Thesis Journal: 

**April 2, 2017**
I turned back to looking at rigging this weekend. The code that I’m working with is the 3D Elmo code from Laura Chen’s Microstories Live project with Shawn. In this project, Laura was able to get Kinect joints working with an export from Blender is js format.

I was able to [rebuild her code and get it working with Kinectron](https://github.com/kinectron/kinectron/tree/rigging/examples/threejs_examples/elmo).

But unfortunately I still don’t understand a lot of what she did to make this work. Including:

* I am wondering how she made the elmo.js file, and why she used 9-bone instead of 25-bone skeleton.
* I am also interested to know how she got the elmo bones to match with the bone locations of the Kinect. My experiments with other files always end up not matching.
* Finally, I am wondering if she knows of other projects or research that use the Kinect skeleton in an avatar in three.js. I am having trouble finding other documentation about this.
I reached out to Laura by email to see if she can help me answer any of these questions.

Before getting Elmo working, I had my own little break through where [I found the joints in a DAE file](https://github.com/kinectron/kinectron/blob/rigging/examples/threejs_examples/coll_skinning/index.html). That was exciting, because I could manipulate the DAE in real time, however, I haven’t yet matched the joints. So, it looked a bit like Triplets of Belleville.

**March 3, 2017**
Although my main focus was moving volumetric video forward this week, I also made some progress on avatars/rigging.

* I had office hours with Todd. He pointed me to the Kinect for Unreal rigging structure and also suggested that I dig through the Kinect SDK for the rigging structure. He also said that Mixamo does have a 25-bone rigging option, as I thought, but that I needed to upload an empty avatar for that option to appear.
* I created an avatar in fuse, then uploaded it to Mixamo and got my 25-bone avatar and a sample animation to go with it.
* I talked with Eve and Or about their project for SXSW, which uses prerecorded animations in Open Frameworks.
Kyle gave me two new avatars with 25-bone skeletons and animations — Marlon dancing!

**February 21, 2017**
...To do this, I spent a lot of time digging into the Kinect2 SDK to learn about the 11 placement properties on each Kinect joint. I learned that the joint properties that I should be using for 3D work are the camera and orientation joints. I learned how to scale the avatar in 3D in three.js, although I still have some work to do on this front (ie. the abnormally long arms. Note that the legs are breaking up because my desk is blocking the Kinect from seeing the floor, that’s not a scaling issue.) I also encountered Vector4 and homogenous coordinates for the first time, which still is confusing to me. If I continue down this route I will need to learn more about life in four dimensions.

Okay, so I’m a long way from getting the live Kinect data to move this avatar in any humanly possible way, but I learned a lot and now understand the challenge here. I dug into the three.js avatar and animation example and now understand how the bone and animation structures are written. The animations are ordered by bone, then by key frame/time, which is the opposite of how they are ordered when coming from the Kinect, which group all joints by the moment in time that they share –– obviously this is how it has to work in real time. Knowing all of this, I then recorded a short 20-frame sequence in Kinectron, and wrote a node.js script to convert it to the hierarchy structure used by the three.js animation. While the animation didn’t translate correctly, it feels like a good start.

Most of this work is in the [Kinectron rigging branch examples on Github](https://github.com/kinectron/kinectron/tree/rigging/examples/threejs_examples).

Here are the things that I would need to learn more about to move forward with this:

* Create or find an avatar with a 25-bone skeleton suited for Kinect data (talk to Todd Bryant)
* Match the avatar, world and Kinect joint data scaling
* Change the animation pipeline in three.js to work in real time
* I may have to alter the Kinect2 library to change the smoothing factor on the Kinect data. Right now it’s very jittery.