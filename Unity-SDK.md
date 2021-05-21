# Getting Started
To get started with the Unity SDK download the latest .unitypackage here: 
<a href="https://github.com/MegadodoGames/DecaMoveSDK/releases/" target="_blank">https://github.com/MegadodoGames/DecaMoveSDK/releases/</a>

In this package in the scenes folder you can find an example scene demenstrating the use of the DecaMoveBehaviour script.

To use the scene you will need to set up unity XR managment or replace the TrackedPosedDrivers in the scene with SteamVR_Tracked_Pose_Drivers or whatever solution you prefer.

After this you should be able to run the scene with the DecaMove connected and see the arrow following the movement of the device. Callibration is currently parred to a single button press, so to calibrate the move simply look forward and click the button on the device.

# DecaMoveBehaviour
The DecaMoveBehaviour should be all you need to implement the DecaMove into your project. Simply place the script onto the GameObject that you want to follow the rotation of the move and you're basically done. 

UnityEvents are provided for single, double, and tripple clicking.

To tell if the move is connected you can check the public state variable, the possible values are:
1. Closed 
No dongle is connected
2. Open
Dongle is connected
3. Paired
Dongle is connected and is paired with the DecaMove
4. Streaming
The DecaMove is connected and streaming data

To calibrate the DecaMove call the Calibrate() function, this will match the DecaMove's rotation with the assigned Head transform.

To send a haptic pulse to the Move simplly call the SendHaptic() function. 

If you end up creating your own MonoBehavior, make sure that Dispose() gets called on the Move object when you are done with it.
