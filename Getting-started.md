# Getting started with Hotham
## Introduction
So you want to get started building something with Hotham? *Awesome*.

Here's how to do it.

## Pre-requisites
### Git LFS
Make sure you've got [Git LFS](https://git-lfs.github.com/) installed and enabled for this repo. You'll have a _real_ bad time if you don't.

### Rust
If you haven't got Rust installed yet, go ahead and install it [from the official website](https://www.rust-lang.org/tools/install). Once you've got `rustup` installed, add the Android target too with

```bash
rustup target add aarch64-linux-android
```

### Cargo APK
[cargo apk](https://crates.io/crates/cargo-apk) is a tool that packages Rust applications into Android APKs so they can be run on mobile headsets. You can install it with: `cargo install cargo-apk`

### Android SDK/NDK and Java JDK 
#### With Android studio
If you're happy with Android studio, you can install them together [from the official website](https://developer.android.com/studio). Note that you *must* use NDK r22b and Android SDK 28 as `ndk-glue` has some issues with newer versions.

#### Without Android studio
If that's not your jam, you can download the NDK directly [here](https://github.com/android/ndk/wiki/Unsupported-Downloads#r22b) and either download the SDK directly, or install it with your system's package manager on [Windows](https://community.chocolatey.org/packages/android-sdk), [macOS](https://formulae.brew.sh/cask/android-sdk) or Linux.

Once you have the SDK installed, make sure you use `sdkmanager` to install `build-tools`. You can read [the docs](https://developer.android.com/studio/command-line/sdkmanager) if you haven't fiddled with `sdkmanager` before.

Important notes:
- Make sure you're using NDK r22b
- Make sure you're using SDK 28
- Make sure you have build-tools installed
- Make sure you have platforms installed

The Java JDK is required for APK signing, so you'll need to install that separately. It's recommended to use the Oracle distribution for best compatibility, but we haven't had any reports of issues using OpenJDK.

### Headset setup
> **NOTE**: Hotham currently supports the Oculus Quest 2. There is some limited support for the Quest 1, but this can't be guaranteed for the future. If you have another device you'd like to use with Hotham, let us know and we'll see what we can do!

> **NOTE**: If you don't own a headset and just want to have a poke around, don't stress. You can skip down to the bottom section for instructions on how to use the Hotham Simulator. But if you really do want to start developing VR applications, buy a Quest 2. If you ask nicely on [the Discord](https://discord.gg/SZEZUX6ZsQ) someone could even share a referral code. 😉 

First, you'll need an Oculus Developer account. Go ahead and set one up.

Once you're done, [put your device into Developer mode](https://developer.oculus.com/documentation/native/android/mobile-device-setup/) and connect it to your machine.

With all that done, you should now be able to see your device from ADB:

````
user@host:~/hotham$ adb devices
List of devices attached
1PASH9B12E0092	device
````

### Simulator setup
> **NOTE**: This can get annoying if you use OpenXR regularly on your device, eg. for playing games. The Steam and Oculus apps both have handy ways of "restoring" the previous OpenXR runtime when you want to go back.

Hotham comes with a lightweight OpenXR simulator to help ease development and run unit tests. To make that work on your device, you'll need to make sure your desktop is using the Hotham Simulator as your default runtime.

#### Windows
You'll need to add/modify the registry key `HKEY_LOCAL_MACHINE\SOFTWARE\Khronos\OpenXR\ActiveRuntime` value so that it points to where you've got `<HOTHAM_LOCATION>\hotham-simulator\hotham_simulator.json`

On my machine this looks like

```
[HKEY_LOCAL_MACHINE\SOFTWARE\Khronos\OpenXR\1]
"ActiveRuntime"="C:\\Users\\kanem\\Development\\hotham\\hotham-simulator\\hotham_simulator.json"
```

You can find more details in the [OpenXR documentation](https://github.com/KhronosGroup/OpenXR-SDK-Source/blob/master/specification/loader/runtime.adoc#windows-active-runtime-location).

#### Linux
On Linux, you'll need to do a little more work. The steps are outlined [in the OpenXR documentation](https://github.com/KhronosGroup/OpenXR-SDK-Source/blob/master/specification/loader/runtime.adoc#linux-active-runtime-location), but you'll essentially need to create your own `active_runtime.json` file in `/etc/xdg/openxr/1/active_runtime.json` that looks something like this:

```json
{
  "file_format_version": "1.0.0",
  "runtime": {
    "api_version": "1.0",
    "name": "Hotham Simulator",
    "library_path": "<HOTHAM_INSTALL_LOCATION>/target/debug/hotham_simulator.dll"
  }
}
```
Then you'll need to install some additional packages [(as per monado docs)](https://monado.freedesktop.org/getting-started.html#deb) and the Vulkan validation layers:  
`sudo apt install libopenxr-loader1 libopenxr-dev libopenxr1-monado`  
`sudo apt install vulkan-validationlayers` 

### Troubleshooting
#### Linux Simulator Rendering Error  
On occasion, Hotham will select the wrong graphics card for rendering. If that happens you'll see an error similar to the following:
```shell
[HOTHAM_VULKAN] Initialising Vulkan..
Required Vulkan instance extensions: ["VK_KHR_surface", "VK_KHR_xlib_surface"]
MESA-INTEL: warning: Performance support disabled, consider sysctl dev.i915.perf_stream_paranoid=0

[HOTHAM_SIMULATOR] Created physical device: 0x55a35592f600
[HOTHAM_VULKAN] Creating logical device..
[HOTHAM_VULKAN] Using device extensions: ["VK_KHR_swapchain"]
WARNING: lavapipe is not a conformant vulkan implementation, testing use only.
../src/gallium/frontends/lavapipe/lvp_device.c:1216: VK_ERROR_FEATURE_NOT_PRESENT
[HOTHAM_SIMULATOR] Destroy called..
[HOTHAM_SIMULATOR] All things are now destroyed
thread 'main' panicked at '!!FATAL ERROR - Unable to initialise OpenXR!!: Requested feature is not available on this device', hotham/src/engine.rs:73:30
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
```

Manually exporting an env variable pointing to the correct icd should remedy the error:    
`export VK_ICD_FILENAMES=/usr/share/vulkan/icd.d/nvidia_icd.json`, substituting `nvidia_icd.json` with your graphics card vendor.

## First build
Phew! You made it through all the pre-requisites. Go ahead and stand up, have a stretch and make yourself a cup of tea/coffee/`your_beverage_of_choice`. You earned it! Don't worry, we'll still be here when you get back.

Done? Good. Let's build this bad boy.

### Building the whole gosh darn thing
Let's build the entire repo, examples and all to make sure that you followed all the steps correctly. Here's the moment of truth:

```bash
cargo build
```

### Troubleshooting
Did it all explode in a fireball? Hopefully not. If it did, go back over the checklist above a couple times and see if you missed anything. If you're still running into issues, just [jump onto the Discord](https://discord.gg/SZEZUX6ZsQ) and we'll be able to sort you out!

## Running an example
Everything built okay? Great! Now let's up the ante. Let's run one of the examples on your headset. Arguably the most fun example is "Crab Saber", so let's run that. 

### Windows
We've helpfully included a couple of Powershell scripts to automate things on Windows. You'll need to [follow these instructions](https://superuser.com/a/106363) before running them.

From the root directory, just run:

```powershell
.\run_on_device.ps1
```

And with any luck you should be good to go.

### Linux / macOS

You know what to do. From the root directory run:

```bash
./run_on_device.sh
```

### Troubleshooting
There are so many things that can go wrong at this step. If you're still having trouble, [jump onto the Discord](https://discord.gg/SZEZUX6ZsQ) and we'll help you out!


## Next steps
Alright! So you've played a bad version of Beat Saber.. now what? Well, more than likely you're going to want to create your first application. We're still in the process of documenting that, but for now, try copying the `simple_scene_example` or `beat_saber_example` directories into a new repository, getting them built and see what you can do with them!