
![Screenshot_20230217_032156-900w](https://user-images.githubusercontent.com/825994/219825600-cbe90718-2213-4957-8bf9-c1118305fd0e.PNG)

Double the number of video frames to any depth for super slow motion

- Enter Input and Output directories
  - The Input directory should contain a sequence of video frame PNG files
  - The Output directory can be left blank to save in a sequentially numbered `run` directory within `output\inflation`
  - The files will be read and processed in alphanumeric order
    - The *Resequence Files* tool can be used to sequentially number a set of PNG files
    - see [[Tools]]
- Choose the number of splits
- Click Interpolate Series
- This will take a long time!
- A standard TQDM progress bar is shown in the console to track progress
