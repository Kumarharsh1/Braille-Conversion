# Braille Conversion

Photo of braille → English text → speech, using a YOLO11s detector that finds and classifies each braille cell.

## How it works

1. **Data:** 3,000 training and 400 validation pages are drawn by code (printed or embossed dots, tilted, blurred, with noise).
2. **Model:** YOLO11s detects 33 classes: a-z, capital sign, number sign and `. , ? ! -`.
3. **Text:** detected cells are sorted into lines and words, then capitals and numbers are applied.
4. **Speech:** gTTS reads the text aloud, inside a Gradio app.

## Screenshots

A computer-drawn page used to test the model:

![Synthetic embossed braille page](images/synthetic-page.png)

Detected cells on a drawn page:

![Detected braille cells with class and confidence](images/detections.png)

The app on an image from outside the training data. The output here is **wrong** (see Limitations):

![Braille Reader app with an incorrect reading](images/app-demo.png)

## Results

| Data | mAP50 | mAP50-95 |
|---|---|---|
| 400 computer-drawn validation pages | 1.00 | 0.99 |

These scores are on drawn images only. Accuracy on real photos has not been measured.

## Run it

1. Open `braille_reader.ipynb` in Kaggle.
2. Set **Accelerator** to GPU T4 ×2 and turn **Internet** on.
3. Choose **Run All** (60 epochs took about 1.6 hours).
4. Open the public Gradio link printed by the last cell.

## Limitations

- English uncontracted (Grade 1) braille only.
- Trained only on drawn pages, so real photos and other drawing styles can be read wrongly.

## Next steps

- Add small placeholder dots (as in the app screenshot) to the training images.
- Fine-tune on labelled real photos (section 7 of the notebook).
