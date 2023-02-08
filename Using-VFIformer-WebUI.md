# Starting Web UI Application

The application can be started in any of these ways:
- `webui.bat`
- `python webui.py`

# Using Web UI

## Frame Interpolation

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

## Frame Search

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
- *See command line examples below*

## Video Inflation

- Enter Input and Output directories
  - The Input directory should contain a sequence of video frame PNG files
  - The Output directory can be left blank to save in a sequentially numbered `run` directory within `output\inflation`
  - The files will be read and processed in alphanumeric order
    - The *Resequence Files* tool can be used to sequentially number a set of PNG files
- Choose the number of splits
- Click Interpolate Series
- This will take a long time!
- A standard TQDM progress bar is shown in the console to track progress

## Tools - Resequence Files

- Enter a path to the files to be resequenced
- Enter a file type
  - this is used to search for files in the input path
  - it's also used to generate the file type for the output filenames
- Enter a base filename for the resequenced files
- Enter a starting sequence number
  - 0 is a typical value
  - a different value might be useful if inserting frames into another sequence
- Enter an integer step
  - 1 is a typical value
  - a different value might be useful in special situations
  - I used this in a [video](https://www.youtube.com/watch?v=rOiALIN805w) to overlay a set of watermarked *real* frames on top of an inflated set of video frames, where I needed each frame to be the next 32nd frame in the overall sequence
- Enter a number padding
  - -1 (automatic) is a typical value
  - this determines the zero-fill of the sequential number, and is used to ensure the frames are alphanumeric-sortable
  - *automatic* will determine this based on the number of files
  - a different value might be useful if inserting frames into another sequence
- Choose whether to rename (checked) or duplicate (unchecked) the files to resequence them
  - it can be handy to have the original set of frames, marked with their original frame ID, for troubleshooting
- Click Resequence Files  
- A standard TQDM progress bar is shown in the console to track progress
