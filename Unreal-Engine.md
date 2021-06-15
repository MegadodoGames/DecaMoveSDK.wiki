# Installing
(At time of this Wiki being updated it is unreleased)
To install the SDK just take the latest zip of the plugin from the releases page and copy it into the plugins folder of the project you want to use it in.

# Blueprints 
This is currently the best way to use the SDK in Unreal Engine. All the functions can be found under the DecaMove section of the right-click menu in the blueprint editor. 

### GetDecaMoveState
This block will return an Enum that you can use in a switch block. The possible return values are:
1. Closed (No dongle detected, does not apply to phones and trackers)
2. Open (Dongle detected, does not apply to phones and trackers)
3. Paired (A device has been paired)
4. Streaming (A device had been paired and is sending data)

### GetDecaMoveRotation 
This gets the calibrated rotation of the DecaMove as a Rotator.

### GetDecaMoveRawRotation 
This gets the uncalibrated rotation of the DecaMove as a Quaternion.

### GetDecaMoveYawOffset
This gets the calibrated yaw offset in radians, you can combine this and raw rotation to get the calibrated rotation.

### CalibrateDecaMove
This takes a forward vector and calibrates the DecaMove so that GetDecaMoveRotation will face that vector. The SDK does not provide the Calibration pose to allow for developers to choose their own method of calibration, so this function must be implemented somewhere. The default usage of this function would be to pass in the forward vector of the HMD. Also as the DecaMove button presses may not be implemented on all devices it may not be best to rely on them for calibration.

### GetDecaMove______Clicked functions
The functions such as GetDecaMoveSingleClicked return true if the move has been clicked in that way since the last time the function is called. Because of this, I suggest that you only ever call these functions from one place in your code to avoid one function call reading true and all others reading false. The button clicks are determined on the device itself so there will be a slight perceived latency for single and double clicks as it is waiting to see if it will be clicked again. Tripple clicks fire instantly. 

### SendDecaMoveHaptic
This function sends a short haptic pulse to the DecaMove, please don't spam it. Instead of producing a continuous haptic, spam will instead send a bunch of smaller pulses that will get buffered, and all eventually get executed. 


# C++
Currently, C++ is not tested, but if you need to call the SDK from a c++ script I would suggest calling the blueprint functions as those are the least likely to change in a refactor. All blueprint functions are contained in the class UDecaMoveBlueprintFunctionLibrary, I'd suggest using a typedef if you're going to be using it often. 

Here's a list of them for your convenience:

    static FRotator       UDecaMoveBlueprintFunctionLibrary::GetDecaMoveRotation()
    static FQuat          UDecaMoveBlueprintFunctionLibrary::GetDecaMoveRawRotation()
    static float          UDecaMoveBlueprintFunctionLibrary::GetDecaMoveYawOffset()
    static FVector        UDecaMoveBlueprintFunctionLibrary::GetDecaMovePostion()
    static EDecaMoveState UDecaMoveBlueprintFunctionLibrary::GetDecaMoveState()
    static bool           UDecaMoveBlueprintFunctionLibrary::GetDecaMoveIsSleeping()
    static void           UDecaMoveBlueprintFunctionLibrary::CalibrateDecaMove(FVector forward)
    static void           UDecaMoveBlueprintFunctionLibrary::SendDecaMoveHaptic()
    static bool           UDecaMoveBlueprintFunctionLibrary::GetIfDecaMoveSingleClicked()
    static bool           UDecaMoveBlueprintFunctionLibrary::GetIfDecaMoveDoubleClicked()
    static bool           UDecaMoveBlueprintFunctionLibrary::GetIfDecaMoveTrippleClicked()
