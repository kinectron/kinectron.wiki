sound source angle - the angle and confidence level of where the audio is coming from.

left is -50, center is 0, right is +50

beam angle - the angle used to record audio that you can set as a "directional microphone".

for recording, we can use KinectAudioSource, an audio buffer

we can use Echo Cancellation to not record PC sound

Speech Recognition has Grammar - what we are listening for, the command we are waiting for someone to say. in code, we have GrammarBuilder, Choices.

if you are doing speech recognition make sure that AutomaticGainControl = false.

```javascript
var grammar = new Choices();
grammar.Add("yes please");
grammar.Add("yes");
grammar.Add("yeah");
grammar.Add("ok");
```

engagement model - we can have a keyword to engage, or a mic indicator for speech-enabled menus.

use feedback and confirmation when doing speech-recognition.

Open Visual Studio and use the Audio Recorder app


## bibliography

* [Kinect 4 Windows (Part 06) - Kinect Audio Fundamentals](https://www.youtube.com/watch?v=OHsvDjyksOA)

* [WASAPI](https://msdn.microsoft.com/en-us/library/windows/desktop/dd371455(v=vs.85).aspx)

* [Using the Kinect as an audio device](https://msdn.microsoft.com/en-us/library/jj883682.aspx)

* [Configuring the DMO](https://msdn.microsoft.com/en-us/library/jj883683.aspx)

* [Audio Stream](https://msdn.microsoft.com/en-us/library/jj131026.aspx)


