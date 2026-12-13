# SkinDx: Skin Lesion Detection

A deep learning web app that analyses photos of skin lesions. A CNN classifies the lesion image with over 98% accuracy, and a U-Net segmentation model outlines the lesion area. Users upload a photo through a simple Streamlit interface and see the result straight away.

> **Note:** SkinDx is a learning project, not a medical tool. Its results must not be used for diagnosis or treatment. Anyone worried about a skin lesion should see a doctor or dermatologist.

## Tech stack

- **Python**
- **TensorFlow / Keras** for both models
- **CNN** classifier built on MobileNetV2
- **U-Net** for lesion segmentation
- **Streamlit** for the web interface
- **OpenCV** and **Pillow** for image processing

## Key features

- **Classification** into seven lesion types (AKIEC, BCC, BKL, DF, MEL, NV, VASC), with the model's confidence and a short plain-English description of each type.
- **Segmentation.** The U-Net predicts the lesion area and the app draws its outline in green on the original photo.
- **Simple interface.** Upload a JPEG or PNG and the results appear on the same page.
- **Sample images** in `SampleIMG/` to try the app without your own photos.

## Screenshots

| Home | Upload | Results |
|------|--------|---------|
| ![Home page](screenshots/Home.png) | ![Upload page](screenshots/UploadImage.png) | ![Classification and segmentation results](screenshots/Results.png) |

## Run it locally

Tested with **Python 3.11**.

```bash
git clone https://github.com/Matiimov/SkinDX.git
cd SkinDX
python3 -m venv .venv
source .venv/bin/activate
pip install tensorflow==2.16.2 streamlit==1.60.0 opencv-python-headless pillow numpy gdown
```

The classifier (`best_model.keras`) is in the repo. The U-Net weights are too large for GitHub, so download them into the project root:

```bash
gdown 1LMzNReIhf-i4vA9KyVNMaVz78zgPNk6T -O unet.weights.h5
```

(or download `unet.weights.h5` manually from [Google Drive](https://drive.google.com/file/d/1LMzNReIhf-i4vA9KyVNMaVz78zgPNk6T/view?usp=sharing))

Then start the app:

```bash
streamlit run Home.py
```

It opens in your browser. Click **Classify Image** and upload a photo, or one of the images in `SampleIMG/`.

## Project structure

```
Home.py                    Landing page
pages/Classify_Image.py    Upload, classification and segmentation
best_model.keras           Trained CNN classifier
unet.weights.h5            U-Net weights (download, see above)
SampleIMG/                 Example lesion images
screenshots/               Screenshots used in this README
logo.png                   App logo
```
