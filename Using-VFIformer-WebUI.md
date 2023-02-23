## Starting Web UI Application

The application can be started in any of these ways:
- `webui.bat`
- `python webui.py`
  - _Command line arguments_
    - `--config_path path` path to alternate configuration file, default `config.yaml`
    - `--verbose` enables verbose output to the console, default False

## Features

* [[Frame Interpolation]] - Divide the time between two frames to any depth, see an animation of result and download the new frames
* [[Frame Search]] - Search for an arbitrarily precise timed frame and return the closest match
* [[Video Inflation]] - Double the number of video frames to any depth for super slow motion
* [[Resynthesize Video]] - Interpolate replacement frames from an entire video for use in movie restoration
* [[Frame Restoration]] - Restore multiple adjacent bad frames using precision interpolation
* [[Video Blender]] - Combine original and replacement frames to manually restore a video
* [[GIF to MP4]] - Animated GIF to Video in One Click
* [[Tools]]
    * File Conversion
        * [[MP4 to PNG Sequence]] - Convert MP4 video to PNG sequence
        * [[PNG Sequence to MP4]] - Convert PNG sequence to MP4 video
        * [[GIF to PNG Sequence]] - Convert GIF to PNG sequence
        * [[PNG Sequence to GIF]] - Convert PNG sequence to GIF
    * [[Resequence Files]] - Rename a PNG sequence for import into video editing software
    * [[Change FPS]] - Change the frame rate for a set of PNG video frames using targeted interpolation
    * [[Options]]
