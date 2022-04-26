# Welcome to Mars Raw Utils!

This project aims to provide a simple means of working with publicly-available raw image data from NASA's Curiosity Rover, Perseverance Rover, and InSight lander. The project provides a set of command line tools for downloading, calibrating, and performing various functions on Mars surface images. As the images are downlinked from the spacecraft, they are uploaded to the mission websites in their unprocessed form (EDR, or Experimental Data Record). Images are made available shortly after the downlink, or up to 24 hours after downlink, depending on requirements set by instrument leads. The Mars Raw Utils (MRU) interfaces with the websites to fetch these images and their associated metadata. Calibration is performed depending on the camera specifications, image compression applied by NASA, and user preference. 

# Data Sources: 

Curiosity: [https://mars.nasa.gov/msl/multimedia/raw-images/](https://mars.nasa.gov/msl/multimedia/raw-images/)

Perseverance: [https://mars.nasa.gov/mars2020/multimedia/raw-images/](https://mars.nasa.gov/mars2020/multimedia/raw-images/)

InSight: https://mars.nasa.gov/insight/multimedia/raw-images/

# Installation
## Ubuntu (prebuilt binaries)
Download the latest .deb file, then in a terminal:
```
cd <directory where you downloaded the file>
sudo apt install ./mars_raw_utils_0.1.3_amd64.deb
```
## MacOS
MRU is installed via Homebrew. Please refer to the [Homebrew](https://brew.sh/) website for instructions if you don't yet have Homebrew installed. Once Homebrew is installed and working, open a terminal and type:
```
brew tap kmgill/homebrew-mars-raw-utils
brew install marsrawutils
```
The installation will take a few minutes as it will first install the Rust compiler then download, build, and install the Mars Raw Utils and accompanying calibration data.

## Windows
MRU can be used either in Windows PowerShell and the Windows Subsystem for Linux (WSL). If you choose the WSL route, refer to Microsoft's [installation instructions](https://docs.microsoft.com/en-us/windows/wsl/install), select the Ubuntu distribution, then follow relavant instructions above.

For Windows PowerShell, download the latest .msi installation package from the releases page. 
## From Source
Check the top-level Readme for the latest instructions as to installing from source. This will require a working and updated Rust installation. 

# Fetching Raw Images
Fetch images from each mission using the mission-appropriate command, such as `msl_fetch_raw`, `m20_fetch_raw`, and `nsyt_fetch_raw`. To see which instruments to use when downloading, type `msl_fetch_raw -i` (replacing `msl` with the `m20` and `nsyt` as needed). Some instruments have shortcuts in there, such as `MASTCAM` which will send both `MAST_LEFT` and `MAST_RIGHT` to the server. Multiple instruments can be used at a time. 

# Image Organization
After a while, a single or ad-hoc directory structure for downloading raw images can get unwieldy and inefficient, especially if you prefer to hold on to images for later usage. A simple recommended structure can follow a mission/sol/instrument/images.png format, such as:
```
MSL/
   3430/
       CCAM/         -> ChemCam
       ECAM/         -> Engineering Cameras
       MAHLI/        -> MAHLI
       MARDI/        -> MARDI
       MCAM/         -> MastCam
   3431/
       ...
M20/
   0313/
       CCAM/         -> CacheCam
       ECAM/         -> Engineering Cameras
       HNAV/         -> Ingenuity Navigation Camera
       HRTE/         -> Ingenuity RTE (color) Camera
       PIXL/         -> PIXL
       SCAM/         -> SuperCam
       SKYCAM/       -> SkyCam
       WATSON/       -> Watson
       ZCAM/         -> Mastcam-Z
   0314/
       ...
NSYT/
   1198/
       IDC/          -> Instrument Deployment Camera
       ICC/          -> Instrument Context Camera
   1199/
       ...
```

# Usage Example:
Say you look at the MSL raw image site and you identify MastCam and MAHLI images that you would like to work on from sol 3451:
```
cd MSL
mkdir -p 3451/MCAM
mkdir -p 3451/MAHLI
cd 3451/MCAM
msl_fetch_raw -c MASTCAM -s 3451
msl_mcam_calibrate -i *jpg -v
cd ../MAHLI
msl_fetch_raw -c MAHLI -s 3451
msl_mahli_calibrate -i *jpg -v
```
This will apply the standard set of decompanding, blemish repair, and debayering to the images. 

Some people prefer the standard companded color that appears on the public websites. For any color images, you can use the `-r` option to skip the decompanding (inverse look-up table) step. 

