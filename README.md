# Handwritten Digit Recognizer

## What this is
Train a CNN on MNIST and run a simple Tkinter GUI to draw a digit and predict it.

## Setup
1. Create a virtual environment (recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate   # linux / mac
   venv\Scripts\activate     # windows
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Train
Run the training script to download MNIST, train, and save the model to `models/mnist_cnn.h5`:
```bash
python train_model.py
```

## Run GUI
After training (or if you have a saved model in `models/mnist_cnn.h5`), run:
```bash
python predict_gui.py
```

## Notes & tips
- Increase `epochs` in `train_model.py` if you want higher accuracy.
- Try `optimizer='adam'` and data augmentation in `train_model.py` for improvements.
# Handwriten-digit-0-9-recognizer-using-python-ai
