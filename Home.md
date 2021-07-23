Welcome to the freemocap wiki!

....I haven't made it yet 😅

Check back soon!!

✨💀✨



# Sample Data 

Download sample data here - doi://10.6084/m9.figshare.15043605

This is the data used in this Twitter post - https://twitter.com/JonMatthis/status/1417864732749582337

The animation was generated with this code - https://github.com/jonmatthis/freemocap/blob/main/freemocap/play_skeleton_animation.py

(Currently that animation code doesn't work on other-people's computers, I think ...)

Here's the structure of the sample data folder - 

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



