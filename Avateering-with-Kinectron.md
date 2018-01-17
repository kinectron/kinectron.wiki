Where things are at (as of 1/15/2018): 

* I tried a lot of different angles with pretty limited success. The main goal was to get fuse/mixamo avatars working in three.js with Kinectron rigging. The main issue is that the Kinect skeleton doesn’t match with the fuse skeleton. So, some translation needs to be done. The biggest help here would be to understand the kinematics of the kinect and the fuse/mixamo avatars. I reached out to some people I know at the Games Center last year for some help understanding this, but couldn't find anyone to help at the time.

Next Steps: 

* Take a look back at avateering with joint positions. I’ve tried this in the past, but [this article](https://blogs.windows.com/buildingapps/2017/04/18/building-telepresence-app-hololens-kinect/#oUYUdZPH2YAEtJiB.97) may have some helpful info. 
* Look back at using fbx from Mixamo. This was originally off the table because the FBX binary format (which Mixamo uses) wasn’t yet supported by three.js. There has been a lot of forward movement on this, though, so it would be helpful to look through [this thread](https://github.com/mrdoob/three.js/issues/9860) and see how far along it is currently.

Helpful Links: 

* Here are [some notes](https://www.evernote.com/shard/s287/sh/fc32f6a1-65a9-4957-89e2-971faf22f4b2/3bb3648f02806a7f) I made about rigging a while back  
*