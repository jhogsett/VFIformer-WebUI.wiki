
![Screenshot_20230217_031421-900w](https://user-images.githubusercontent.com/825994/219824616-7340049a-3bbd-44b1-a2c5-a80b6d2a8195.PNG)

Divide the time between two frames to any depth, see an animation of result and download the new frames

- Click the upper left panel or drag and drop a *before* frame
- Do the same for the lower left panel, for an *after* frame
  - sample images can be found in the `images` directory
- Choose the number of splits
  - The number of created "between" frames will be (2 ** splits - 1)
  - A large split count will take a long time to complete
  - 10 splits took > 8 minutes on my system with the example images
- Click Interpolate
  - When the split count is > 1, a progress bar is shown in the console window
- When the process completes, an animated GIF shows the result of the interpolation
- The original and generated PNG frames are saved in a sequentially numbered `run` directory within `output\interpolation`
- The animated GIF preview file and a ZIP of the frames are also saved
- The GIF, ZIP and a TXT file report are downloadable from the UI
