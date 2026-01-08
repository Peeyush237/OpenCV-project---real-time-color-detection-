# OpenCV Color Object Tracking

A real-time color object detection and tracking system using OpenCV and Python. This project detects colored objects through a webcam feed, draws bounding circles around detected objects, and saves the output as a video file.

## Features

- 🎨 **Multi-Color Detection**: Detects 6 different colors (Red, Green, Blue, Yellow, White, Black)
- 📹 **Real-time Processing**: Live webcam feed with real-time color detection
- 🎯 **Shape Filtering**: Uses circularity detection to filter out non-circular objects
- 💾 **Video Recording**: Automatically saves the processed video output
- 🖼️ **Visual Feedback**: Displays detected objects with colored circles and labels

## Screenshots

![Detection Example 1](Screenshot%202026-01-09%20005220.png)
![Detection Example 2](Screenshot%202026-01-09%20005310.png)
![Detection Example 3](Screenshot%202026-01-09%20005731.png)

## Requirements

- Python 3.x
- OpenCV (cv2)
- NumPy
- PIL (Pillow)
- IPython (for Jupyter notebook display)

## Installation

1. Clone this repository:
```bash
git clone <your-repo-url>
cd openCV-project
```

2. Install the required dependencies:
```bash
pip install opencv-python numpy pillow ipython
```

## Usage

1. Open the `code.ipynb` notebook in Jupyter Notebook or JupyterLab
2. Make sure your webcam is connected and accessible
3. Run all cells in the notebook
4. The program will:
   - Access your webcam (camera index 0)
   - Display real-time color detection
   - Save the output video as `color_object_tracking.mp4`
5. Press `Ctrl+C` or interrupt the kernel to stop the program

## How It Works

1. **Color Range Definition**: The project uses HSV color space with predefined ranges for each color:
   - Red: Uses two ranges (0-10 and 170-180) due to wraparound in HSV
   - Green: HSV range (36-86)
   - Blue: HSV range (94-126)
   - Yellow: HSV range (20-30)
   - White: HSV range with high value (200-255)
   - Black: HSV range with low value (0-50)

2. **Image Processing Pipeline**:
   - Converts BGR frames to HSV color space
   - Creates binary masks for each color using `cv2.inRange()`
   - Applies morphological operations (erosion and dilation) to reduce noise
   - Finds contours of detected color regions

3. **Object Detection**:
   - Filters contours by area (minimum 500 pixels)
   - Calculates circularity to filter circular objects (circularity > 0.6)
   - Draws circles around detected objects
   - Labels each detected object with its color name

4. **Output**:
   - Displays processed frames in real-time
   - Saves the video output at 20 FPS

## Configuration

You can customize the following parameters in the code:

- `frame_width` and `frame_height`: Output video resolution (default: 600x400)
- `VideoCapture(0)`: Camera index (change 0 to use a different camera)
- Color HSV ranges: Adjust the `color_ranges` dictionary to fine-tune color detection
- Minimum area threshold: Currently set to 500 pixels
- Minimum radius: Currently set to 10 pixels
- Circularity threshold: Currently set to 0.6

## Output

The program generates a video file named `color_object_tracking.mp4` in the project directory, containing all the processed frames with detected objects highlighted.

## Notes

- The program requires a webcam to function
- Red color detection uses two HSV ranges due to the wraparound nature of hue values
- The circularity filter helps reduce false positives by focusing on circular objects
- Press `Ctrl+C` or interrupt the kernel to gracefully stop the program

## License

This project is open source and available for educational purposes.

## Contributing

Feel free to fork this project and submit pull requests for any improvements!
