![image](https://user-images.githubusercontent.com/825994/217652393-dccd753d-b4bb-4851-a7f5-19d48260a08e.png)

Resequence video frame files for import into video editing software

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
    - It could also be used to keep only changed frames from a video where each frame was repeated the same number of times
- Enter a number padding
  - -1 (automatic) is a typical value
  - this determines the zero-fill of the sequential number, and is used to ensure the frames are alphanumeric-sortable
  - *automatic* will determine this based on the number of files
  - a different value might be useful if inserting frames into another sequence
- Choose whether to rename (checked) or duplicate (unchecked) the files to resequence them
  - it can be handy to have the original set of frames, marked with their original frame ID, for troubleshooting
- Click Resequence Files  
- A standard TQDM progress bar is shown in the console to track progress
