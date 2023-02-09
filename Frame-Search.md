![image](https://user-images.githubusercontent.com/825994/217733364-14130e35-18aa-4bd3-922c-cbb65e88c8bb.png)

Search for a frame at a precise time between two frames and return the closest match

- Click the upper left panel or drag and drop a *before* frame
- Do the same for the lower left panel, for an *after* frame
  - sample images can be found in the `images` directory
- Choose the search depth
  -  tip: use a deep search depth for high precision
- Enter a minumum and maximum search range
- Click Interpolate
- The closest matching frame will shown in the preview window
- The generated PNG is saved in a sequentially numbered `run` directory within `output\search`
- It is also made available for download from the UI

Example: Find the frame precisely at sqrt(2)/2 of the way between two frames:

- Use sample images *images/image0.png* and *images/image1.png*
- Set search depth to *50*
- Set minimum and maximum targets to *0.7071067812*, *0.7071067813*
- Click Interpolate
- The frame file *frame@0.7071067812357796.png* is synthesized
  - Progress can be checked in the console
  - On my system, the search took 15 seconds and reached a depth of 36 splits at 2.27 it/s
  - To render this frame using the normal Deep Interpolation process would take the equivalent of 5,000 years!
