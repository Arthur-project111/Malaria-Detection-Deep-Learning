# Trained Models

This project implements two binary classifiers for malaria blood cell images:

1. **Baseline CNN:** A convolutional neural network trained from scratch with 1,699,009 trainable parameters.
2. **MobileNetV2:** An ImageNet-pretrained feature extractor with frozen backbone weights and a trainable classification head containing 1,281 parameters.

## Reproducing the Models

1. Open `Malaria_Deep_Learning_Project.ipynb` in Google Colab.
2. Install the dependencies if required.
3. Load the malaria dataset using TensorFlow Datasets.
4. Run the preprocessing and dataset splitting cells.
5. Run the baseline CNN training and evaluation cells.
6. Run the MobileNetV2 training and evaluation cells.
7. Save the trained models using `model.save()` and `transfer_model.save()`.

The resulting model files are named `baseline_cnn.keras` and `mobilenetv2.keras`.

The notebook includes the model architectures, training configurations, experimental evaluation, and model-saving procedures. Results may vary slightly between runs due to hardware and training randomness.
