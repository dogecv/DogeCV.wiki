![](https://i.imgur.com/QfRkLt4.jpg)
**STATUS:** _70% Competition Ready_   
**LAST UPDATED:** _12/31/2017 with DogeCV 1.0_

# About
The Cryptobox detector is used to get positions of each column inside a cryptobox. This can be used to align your robot with a certain collumn of the cryptobox.

### Todo
- Better Motion tracking 
- Col. Label Memory
### Known Issues
- Jeans
### Credits
- Levi

# Details

# Usage

## Tuning

## Parameters
- `detectionMode` - Mode used to detect, `RED` and `BLUE` are currently only implemented modes, each representing which color you what to detect.
- `rotateMat` - Rotate the image when processing (wont be visible on preview, change this if you see detections working horizontally) [Usually: Landscape = false, Portrait = true]

## Returned Data
Currently this detector returns the following:
- `isCryptoBoxDetected()` - Is the full box detected?
- `isColumnDetected()` - Is at least one column detected?
- `getCryptoBoxLeftPosition()` - Get the left column position (int on x-axis)
- `getCryptoBoxCenterPosition()` - Get the center column position (int on x-axis)
- `getCryptoBoxRightPosition()` - Get the right column position (int on x-axis)
- `getCryptoBoxPositions()` - Array on Ints that represent columns found, in order from left to right
# Changelogs