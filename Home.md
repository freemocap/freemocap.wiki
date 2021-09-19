Welcome to the freemocap wiki!

....I haven't made it yet 😅

Check back soon!!

✨💀✨



# Sample Data 

Download sample data from figshare here - https://doi.org/10.6084/m9.figshare.15043605.v1

This is the data used in this Twitter post - https://twitter.com/JonMatthis/status/1417864732749582337

The animation was generated with this code - https://github.com/jonmatthis/freemocap/blob/main/freemocap/play_skeleton_animation.py


Here's the structure of the sample data folder  - 

NOTE - This iteration does not contain MediaPipe data, and some of the OpenPose output has been removed from this file to make the file size smaller)

 * /DLCData/
    -  Data from deeplabcut
 * /DataArrays/ 
    - Saved `.npy` files containing the 2d and 3d data from this recording (this is the good stuff, see below!)
 * /CalVideos/ 
    - The first 2 seconds on the raw videos, clipped for Anipose/Charuco board camera calibration
 * /SynchedVideos/ 
    - The videos used in the 3d reconstruction (theoretically) each video has the same number of frames and each frame corresponds to the same time period (i.e. frame #23 of camera#2 is the same period of time as frame#23 of camera#3)
 * /RawVideos/ 
    - The raw videos pulled from the cameras during the recording phase
 * sesh_21-07-20_165209_calibration.yaml 
    - Camera calibration information (i.e. Camera 6 degree of freedom position (3 translation, 3 rotation) and camera projection matrices too, I think)
 * sesh_21-07-20_165209_config.yaml 
    - Configuration file for this session, contains paths and stuff (maybe problematically linked to the computer that recorded the data? )
 * sesh_21-07-20_165209_outVid.mp4
    - ✨💀✨


## Data Arrays (i.e. the good stuff!)

The `/DataArrays/` folder contains `.npy` files, each of which holds a numpy array with the 2d or 3d data used in this recording session. The format between the data from different source (e.g. openPose and DeepLabCut) is conserved, so similar code can be used to access/visualize the data from disparate sources (this practice will make it easy for use to add other tracking software later, hopefully). 

 * 2D data is in a 4-D numpy array with the following format
   - `{dataSource}_nCams_nFrames_nImgPts_XYC` where the underscores define the axes of the array 
      - axis 0 = number of cameras
      - axis 1 = number of recorded Frames
      - axis 2 = number of tracked image points
      - axis 3 = dimention - pixelX, pixelY, Confidence (between 0 and 1, where 1 is a high quality tracked point)
   e.g. you can access the X data  from Camera1 on frame#42 for tracked image point #12 from the OpenPose tracker via - 
      - `openPose_nCams_nFrames_nImgPts_XYC[1,42,12,0]`

 * 3D data is in a 3-D numpy arrwy with the following format
    - `{dataSource}_fr_mar_dim` where the underscores define the axes of the array 
      - axis 1 = number of recorded Frames
      - axis 2 = number of tracked image points
      - axis 3 = dimention - [X, Y, Z]
   e.g. you can access the X data  from frame#42 for tracked image point #12 from the OpenPose tracker via - 
      - `skel_fr_mar_dim[42,12,0]`


Here's a very simple script to plot all the 3d skeleton (openpose) points as a 3d scatter plot on a single frame (`frameNum = 200`)

NOTE - I'm in a rush today, so I don't have time to check this code to my satisfaction, but hopefully it helps you catch the vibe!

```python
import numpy as np
from pathlib import Path 
import matplotlib.pyplot as plt

sessionPath = Path([insert_path_here]) #replace this with path to the unzipped session data folder, e.g. Path(r'C:/Users/Me/session_data_folder')
dataArrayPath = sessionPath / 'DataArrays'

skel_fr_mar_dim = np.load(dataArrayPath / 'openPoseSkel_3d.npy') #load 3d open pose data

#openPoseData_nCams_nFrames_nImgPts_XYC = np.load(dataArrayPath / 'openPoseData_2d.npy') #2d data too, if you're into that

frameNum = 200 #just pulling out the data from frame 200 here

sk_x = skel_fr_mar_dim[frameNum, :, 0]  # skeleton x data
sk_y = skel_fr_mar_dim[frameNum, :, 1]  # skeleton y data
sk_z = skel_fr_mar_dim[frameNum, :, 2]  # skeleton z data

fig = plt.figure()
ax = plt.axes(projection = '3d')
ax.scatter3D(sk_x, sk_y, sk_z, marker=".", color="k", s=4.0)


mx = np.nanmean(sk_x)
my = np.nanmean(sk_y)
mz = np.nanmean(sk_z)

axRange = 500

ax.set_xlim(mx - axRange, mx + axRange)
ax.set_ylim(my - axRange, my + axRange)
ax.set_zlim(mz - axRange, mz + axRange)
plt.show()
#You did it!
```