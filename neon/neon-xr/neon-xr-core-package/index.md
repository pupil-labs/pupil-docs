# The Neon XR Core Package

Using the Neon XR Core Package in your Unity project enables you to receive eye tracking data from a Neon device over a local network in real-time, as well as send [Events](/data-collection/events/).

The Neon XR Core Package also assists you by automatically converting all incoming eyetracking data Neon's default scene camera coordinate system to the virtual reality coordinate system.

The Package can be used with even the latest Unity versions (currently Unity 6000.X, at the time of this writing).

## Adding Neon XR to Your Project

The [**Neon XR Unity package**](https://github.com/pupil-labs/neon-xr) enables you to receive eye tracking data from a Neon module in your Unity project in real-time.

To integrate it into your project, follow these steps:

1. Add the `Neon XR` package in the Package Manager.
   1. Select `Window -> Package Manager`
   2. Select `+ -> Add Package from git URL…`
   3. Insert ` https://github.com/pupil-labs/neon-xr.git?path=/com.pupil-labs.neon-xr.core`.
1. If your project does not use Addressables, create default Addressables settings.
   1. Select `Window -> Asset Management -> Addressables -> Groups`.
   2. Click on `Create Addressables Settings`.
   3. If legacy bundles are detected, click on `Ignore`.
1. Select `Pupil Labs -> Addressables -> Import Groups`. After this step, the `NeonXR Group` should appear in the `Addressables Groups` window (you can open this window again following step 2.1).
1. In the `Addressable Groups` window, select `Build -> New Build -> Default Build Script`.
1. Copy the `NeonXR` prefab from `Assets -> PupilLabs -> Prefabs` in the Project Browser into the scene.
1. Locate the `Neon Gaze Data Provider` component on the GameObject, `NeonXR/PupilLabs`.
1. To receive & process data, add your [own listener](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/events/how-to-subscribe-to-and-unsubscribe-from-events) for the `gazeDataReady` event (see `GazeDataVisualizer.OnGazeDataReady` for an example of visualizing the received gaze data in 3D).

## Connecting to Neon

The Neon Companion app publishes the data it generates to the local network using the [Real-time API](/real-time-api/). The Neon XR Core package contains a client to receive this data and map it into the 3D virtual world. By default, it tries to connect to the first Neon device it detects on the network.

You will know when the Neon XR Core package has established a successful connection when you see `[DnsDiscovery] received response from: ...` and `[RTSPClientWS] X messages processed` in the Unity Console.

::: tip
You can stream & receive data in your Unity program without starting a recording in the Neon Companion app.

Note that the real-time reception rate can be constrained by Unity's update rate, so if you need a higher sample rate, either run your Unity gaze routine in a dedicated thread or you run a Companion app recording in parallel. If you run a Companion app recording, you can convert it to VR coordinates post-hoc with [this script](https://gist.github.com/rennis250/9f58b93aec81d17d54a71d19e06b477a).
:::

You can configure the connection behaviour by editing the `config.json` file of the app. This file should be located in the app's [`persistent Data Path`](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/Application-persistentDataPath.html), similar to the default `MRTK3 Template Project` path:

```
\Android\data\org.MixedRealityToolkit.MRTK3Sample\files\config.json
```

If you have already done a [Mount Calibration](../build-your-own-mount/index.md#calibrating-the-mount), then you can copy this file to your custom app's `persistent Data Path` and the Neon XR Core package will automatically detect it.

You can also edit the `config.json` by copying it to your computer, modifying the values, and then copying it back to the headset.

It contains a field `rtspSettings` with the following keys:

| Field          | Description                                                                                                                                                                       |
|----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `autoIP`       | Enables the automatic discovery of Neon devices connected to the local network. The first detected device will be used.                                                           |
| `deviceName`   | If not empty, only devices with the provided name can be discovered.                                                                                                              |
| `ip`           | This IP address will be used if automatic discovery is disabled.                                                                                                                  |
| `useUdp`       | A boolan value indicating if data should be transmitted via UDP.                                                                                                                  |
| `port`         | The port on the Companion device that the Unity app should connect to for data streaming. The default should cover the vast majority of use cases.                                |
| `dnsPort`      | The port used for discovering devicees on the network. The default should cover the vast majority of use cases.                                                                   |
| `timeEchoPort` | The port on the Companion device that the Unity app should use when computing clock offsets for offset-corrected Events. The default should cover the vast majority of use cases. |
