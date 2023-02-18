
![Screenshot_20230217_031935-900w](https://user-images.githubusercontent.com/825994/219825504-8c495240-12ba-4718-bfb3-d11a1752772a.PNG)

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

- Use sample images *images/image0.png* and *images/image2.png*
- Set search depth to *50*
- Set minimum and maximum targets to *0.7071067811865476*, *0.7071067811865477*
- Click Interpolate
- The frame file *frame@0.707106781186547.png* is synthesized
  - Progress can be checked in the console
  - On my system, the search took 28 seconds and reached the maximum depth of 50 splits at 1.77 it/s
  - To render this frame using the normal Deep Interpolation process would take 36 million years!
