🎨 General Image Filter App
A Streamlit-based web application that allows users to upload images, apply a variety of filters (like Gaussian Blur, Canny Edge Detection, Grayscale, and JPEG compression), preview results side-by-side, and download the processed images.

📑 Table of Contents
Demo

Features

Installation

Usage

Available Filters

Examples

Dependencies

Configuration

Troubleshooting

Contributors

License

🚀 Demo
Try the app live (if deployed): [Link Placeholder]
Otherwise, follow the Installation steps to run locally.

✨ Features
📤 Upload .jpg, .jpeg, or .png images

🎛️ Choose from a variety of filter effects:

Gaussian Blur

Canny Edge Detection

Black and White (Grayscale)

JPEG Quality Compression

🖼️ Side-by-side image comparison (Original vs. Filtered)

💾 Download processed images in .jpeg or .png formats

🔄 Reset app state easily with a sidebar button

🛠 Installation
Make sure you have Python 3.7 or later installed.

Clone the repository:

bash
Copy
Edit
git clone https://github.com/HariharanMan/Image-Filter-App.git
cd Image-Filter-App
Create a virtual environment (optional but recommended):

bash
Copy
Edit
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
Install required dependencies:

bash
Copy
Edit
pip install -r requirements.txt
Run the Streamlit app:

bash
Copy
Edit
streamlit run app.py
📸 Usage
Launch the app using Streamlit (streamlit run app.py).

Use the uploader widget to select an image.

Choose a filter from the sidebar.

Adjust filter parameters interactively.

View both original and processed images side-by-side.

Download the filtered image in the desired format.

🧪 Available Filters
Filter	Description
No Filter	Displays the original image.
Gaussian Blur	Applies a blur effect using a customizable kernel size and sigma.
Canny Edge Detection	Detects edges in grayscale using threshold-based hysteresis.
Black and White	Converts image to grayscale (single channel).
Quality Adjustment	Compresses the image with user-defined JPEG quality setting.

📷 Examples
Original vs. Gaussian Blur
(Sample images go here if available)

Original vs. Canny Edge Detection
(Sample images go here if available)

📦 Dependencies
Streamlit

OpenCV-Python

NumPy

Install all at once with:

bash
Copy
Edit
pip install -r requirements.txt
If requirements.txt is missing, install manually:

bash
Copy
Edit
pip install streamlit opencv-python numpy
⚙️ Configuration
Display Settings:

MAX_DISPLAY_WIDTH: Resize images for display to a max width of 600px

MAX_DOWNLOAD_WIDTH: Resize processed images for download to a max width of 1000px

App Layout:

Wide layout with sidebar always expanded

Sidebar provides reset button and filter controls

🧯 Troubleshooting
Problem	Solution
ModuleNotFoundError	Ensure all dependencies are installed via pip install -r requirements.txt.
Image not showing	Ensure image format is .jpg, .jpeg, or .png.
Download fails	Check permissions or browser download settings.
App not launching	Make sure you are running streamlit run app.py from project directory.

👨‍💻 Contributors
HariharanMan – Creator and Developer

Feel free to fork or contribute!

📄 License
This project is licensed under the MIT License. See LICENSE for details.
