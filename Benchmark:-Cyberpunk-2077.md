## Spec
- **Game**: Cyberpunk 2077 v1.12
- **OS**:  Windows Server 2019 (windows-2019)
- **Instance**: 12vCPU 32GB RAM (n1-custom-12-32768)
- **GPU**: NVIDIA Tesla T4 Virtual Workstation (nvidia-tesla-t4-vws)
- **Game Resolution**: 1800x1200 Windowed Borderless (Surface Go; a smidge above 1080p)
- **Game Config**
-- Field of View set to 90, Film Grain Off, Chromatic Aberration Off (all personal preference, also makes parsec's video encode easier)
-- RTX and DLSS as per charts
-- All other performance and graphics settings set to absolute maximum (incl. RTX sub-settings).

## Benchmark Run
- Middle of 3 runs for each config was chosen, no aggregation. 
- All loads from the same save point, starting capture at the "Prologue" message and ending with Big Joe placing his gun on the table (screenshot) 
- Fresh restart after config changes.  
- Benchmark taken using CapFrameX on the cloud host (hence 60+ fps results)
- Cloud host controlled via Parsec running h264 @ 60fps with the following custom config:
````
encoder_bitrate = 50
encoder_min_bitrate = 50
encoder_vbv_max = 3000
encoder_max_qp = 22
````

![choomba](https://user-images.githubusercontent.com/24873663/107174492-18a19700-6a16-11eb-9a0e-91327c6dce75.jpg)

## Benchmark Results 
- **RTX Off, DLSS Quality**: 56fps average with 74% delivered above 60fps which makes for preem gameplay over Parsec.
- **RTX On, DLSS Performance**: 39fps average with 93% delivered above 45fps which is bearable if you're used to console gaming.

Across all tests, GPU usage sat at a constant 98% while CPU average was 55% peaking at 70%.  Both CPU and GPU usage drop to ~20% in the pause menu.

![Cyberpunk2077_ComparisonChartExport_fps](https://user-images.githubusercontent.com/24873663/107173826-76cd7a80-6a14-11eb-8dd7-b99ec21baff4.png)
![Cyberpunk2077_ComparisonChartExport_fps](https://user-images.githubusercontent.com/24873663/107173601-e1ca8180-6a13-11eb-988f-c577ad4deee9.png)

## Anecdotal Notes
- Prior testing with 8vCPU showed that CPU may have been a bottleneck, also causing excess pop-in and texture issues.
- Capping to 60fps to match Parsec probably isn't such a bad idea and may give GPU a bit of extra time to optimise DLSS (speculative)