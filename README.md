# DSCI 552 – Machine Learning for Data Science: Final Project

[View Final Project Assignment PDF]: ()

## Environment Requirements

This project was developed and tested using Visual Studio Code and a Python virtual environment.

The tested environment used:

- **Python:** 3.12.16
- **TensorFlow:** 2.16.2
- **Keras:** 3.3.3
- **NumPy:** 1.26.4
- **pandas:** 2.2.3
- **scikit-learn:** 1.10.0
- **Matplotlib:** 3.11.2
- **Pillow:** 13.0.0

Python 3.12 is recommended to maintain compatibility with the tested TensorFlow environment.

## Installation

1. Install Python 3.12.
2. Create and activate a virtual environment:

   ```bash
   python3.12 -m venv tensorflow312
   source tensorflow312/bin/activate
   ```

   On Windows, activate it using:

   ```bash
   tensorflow312\Scripts\activate
   ```

3. Install the project dependencies:

   ```bash
   python -m pip install --upgrade pip
   pip install -r requirements.txt
   ```

4. Register the environment as a Jupyter kernel:

   ```bash
   python -m ipykernel install --user --name tensorflow312
   ```

5. Open the notebook in VS Code or Jupyter and select the corresponding Python 3.12 kernel.

## Hardware Compatibility

For supported Apple Silicon systems, the requirements file includes `tensorflow-metal` for optional GPU acceleration.

Other systems can run the notebook using CPU execution or an appropriately configured TensorFlow environment. GPU availability and acceleration depend on the operating system and hardware.

## Dataset

The notebook expects the image dataset to be organized into training and testing directories, with separate subdirectories for each of the seven scene classes.

