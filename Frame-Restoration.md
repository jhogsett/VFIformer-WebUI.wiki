![Screenshot_20230217_034108z-900w](https://user-images.githubusercontent.com/825994/219825935-580d67f6-c2c0-49a0-a240-06a6bca1babc.PNG)

| <img src="https://user-images.githubusercontent.com/825994/219827833-c60c4615-22dc-4ce5-aba3-9580b67ee67a.gif" width="400"> | <img src="https://user-images.githubusercontent.com/825994/219827610-c758257f-51fc-4bc0-8470-0d8d4c353ad0.gif" width="400"> | 
|:--:|:--:| 
| Original - Damaged Frames | Replacement - Restored Frames |

Frame Restoration uses Frame Search to create restored frames for a set of adjacent damaged ones
 - The count of damaged frames and a pair of outer clean frames are provided
 - Targeted interpolation is used to resynthesize a set of replacement frames at precise times

## Important

- Provide only CLEAN frames adjacent to the damaged ones
    - The frames should not cross scenes
    - Motion that is too fast may not produce good results
- Set Frames to Restore to the exact number of needed replacement frames for accurate results
- Frame Search Times shows the fractional search times for the restored frames
    - Example with 4 frames:
    - If there are 2 good frames A and D and 2 bad frames b and c:
        - A---b---c---D
        - Replacement frame B is 1/3 of the way between frames A and D
        - Replacement frame C is 2/3 of the way between frames A and D
        - Targeted Interpolation creates synthesized frames at these precise times
- Set Search Precision to the search depth needed for accuracy
    - Low Search Precision is faster but can lead to repeated or poorly-timed frames
    - High Search Precision takes longer but can produce near-perfect results
- Predicted Matches estimates the frame times based on Frames to Restore and Search Precision
    - Actual found frames may differ from predictions
    - A warning is displayed if Search Precision should be increased due to repeated frames
