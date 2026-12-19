# XStreaming Android · Xbox Remote Play

[Download the 60-second comparison](./xstreaming-363.mp4) · [Pull request #363](https://github.com/Geocld/XStreaming/pull/363)

The five original silent 3.1, WFG and baseline recordings below start with a run along the same stretch of pavement and end with a camera turn. They keep the in-game HUD and the Android screen recorder’s original frame timestamps. Download the files for playback. A 60 Hz display cannot present every frame from the 3× and 4× clips at normal speed.

| Capture | Picture changes in 4.7 s | Changes/s | Presents/s | P95 present interval |
| :-- | --: | --: | --: | --: |
| [Frame generation off](https://raw.githubusercontent.com/AreChen/XStreaming/b790a1be7ce96fc132f27eec8de0021fdb86b746/pr363/off.mp4) | 142 | 30.2 | 59.9 | 30.30 ms |
| [WFG Balanced 2×](https://raw.githubusercontent.com/AreChen/XStreaming/b790a1be7ce96fc132f27eec8de0021fdb86b746/pr363/wfg-2x.mp4) | 281 | 59.8 | 59.9 | 24.24 ms |
| [FrameFlow VK 2×](https://raw.githubusercontent.com/AreChen/XStreaming/b790a1be7ce96fc132f27eec8de0021fdb86b746/pr363/frameflow-2x.mp4) | 282 | 60.0 | 59.8 | 18.18 ms |
| [FrameFlow VK 3×](https://raw.githubusercontent.com/AreChen/XStreaming/b790a1be7ce96fc132f27eec8de0021fdb86b746/pr363/frameflow-3x.mp4) | 423 | 90.0 | 89.9 | 12.12 ms |
| [FrameFlow VK 4×](https://raw.githubusercontent.com/AreChen/XStreaming/b790a1be7ce96fc132f27eec8de0021fdb86b746/pr363/frameflow-4x.mp4) | 564 | 120.0 | 119.8 | 12.12 ms |

## Reading the numbers

- HONOR YLP-W00, Adreno 840, 165 Hz. The Android native test build combines [#363 at 8ef013b](https://github.com/AreChen/XStreaming/commit/8ef013bb7f281c402c1b632f95170ee8f02649eb) with the resolution changes from [#364](https://github.com/Geocld/XStreaming/pull/364). All five Xbox streams were 2560 × 1440 at about 60 fps. The game delivered roughly 30 distinct pictures per second.
- Each run used a separate live session or take. Traffic, direction, sunlight and camera movement vary. Both engines used Balanced and automatic input detection. FrameFlow used Edge guard. The HUD reported FSR to 3200 × 1800 with FrameFlow and with frame generation off. WFG showed 2560 × 1440 with no FSR indicator. These clips illustrate motion and edge artifacts under those settings. They cannot establish which interpolation algorithm gives the best image on identical input.
- **Picture changes** estimate visible motion during the run from 1.5 s up to 6.2 s. For each frame of the original 2560 × 1708 screen recording, take the centered 58% of the width and 43% of the height, area-downsample luma to 320 × 160 and compare it with the preceding frame. Count mean absolute differences of at least 0.5 on an 8-bit scale. Compression noise and virtual controls can affect the estimate. At a threshold of 1.0 the off result was 30.0/s, and all four enabled results were unchanged. The method cannot tell whether a generated frame is geometrically correct.
- **Presents** come from the visible SurfaceView’s SurfaceFlinger timestamps, including repeated pictures. The time origin of the first sample is approximately aligned to the recording. The two measurements use separate clocks. This short test does not measure input latency, long-term thermals or panel scanout.
- The individual H.264 files are resized to 1600 × 1068 with the same frame count and PTS as the originals. Measurements precede this re-encode. The edited version uses a 60 fps timeline, with crops and playback speed changes. The archival recordings retain their original motion. The LSFG 4.0 preview is labeled separately.


## LSFG4-VK preview

[LSFG4-VK](https://github.com/AreChen/LSFG4-VK) is our independent Vulkan implementation of the host runtime for LSFG 4.0. The model comes from the user's licensed copy of Lossless Scaling. **The 4.0 player integration is a preview, separate from the 3.1 code in PR #363.**

The opening uses 145 distinct frames selected from the original 1440p recording with frame generation off. We removed repeated pictures at a mean absolute luma difference threshold of 1.0 and replayed the 30 FPS sequence through LSFG4-VK on the Adreno 840. The 144 intermediates are actual device outputs. The two views have the same input timestamps normalized to 30 FPS.

Run Lab is our own rendered scene. We can compare the predictions with real renders at the same times, including moments with rapid occlusion. The 720p shot at 00:33.6 uses a selected frame where a second outline is particularly easy to see. The 1440p platform comparison measures agreement with the Windows app. Across the two held-out game clips, 4.0 helped the more distant background while the narrow band next to the character still showed errors. See the [runtime validation](https://github.com/AreChen/LSFG4-VK/blob/main/docs/testing.md) for the full comparison.

The final 4.0 measurements are separate live 1440p Xbox sessions on the same tablet with FSR and 85% flow. Each 30 FPS run lasted about eight seconds. The images are stills from those sessions. The labels count Android video-layer presentations, including any repeats. They do not establish sustained frame rates or input latency.

## Video guide

| Time | What to watch |
| --- | --- |
| 00:02.4 | The same Xbox recording replayed at 30 FPS and at 60 FPS through LSFG4-VK |
| 00:07.2 | A closer look at the runner's shoulders at half speed |
| 00:12.0 | Original FrameFlow 3.1 captures at 2×, 3× and 4× |
| 00:16.8 | WFG and FrameFlow 3.1 at 2×, followed by a camera turn |
| 00:25.2 | Run Lab, our controlled 3D test scene |
| 00:27.6 | True frames, 3.1 with the updated guard and 4.0 on the same inputs |
| 00:33.6 | Freeze on the cap and lane markings |
| 00:38.4 | Android LSFG4-VK at 2×, 3× and 4× at one-sixth speed |
| 00:45.6 | True frames, Windows Lossless Scaling 4.0 and Android LSFG4-VK |
| 00:50.4 | Two game clips with alternate frames withheld, predicting 15 FPS to 30 FPS |
| 00:55.2 | 4.0 live video-layer presentation rates |
