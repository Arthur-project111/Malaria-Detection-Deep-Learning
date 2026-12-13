# Malaria Detection Using Deep Learning

## Project Overview

This project investigates the application of deep learning to malaria parasite classification using microscopic red blood cell images.

Two architectures are compared: a convolutional neural network (CNN) trained from scratch and a MobileNetV2 model using pretrained ImageNet features.

**Research Question:** Can frozen MobileNetV2 transfer learning outperform a CNN trained from scratch for malaria blood cell classification?

## Dataset

The project uses the NIH malaria cell image dataset available through TensorFlow Datasets.

- Total images: 27,558
- Classes: Parasitized and Uninfected
- Input dimensions: 128 × 128 × 3
- Pixel normalization: 0–1
- Training/validation/testing split: 70% / 15% / 15%

Dataset source: https://www.tensorflow.org/datasets/catalog/malaria

The split is image-level rather than patient-level. Results may therefore overestimate generalization to independent patients.

## Models

### Baseline CNN

- Three convolutional blocks with 32, 64 and 128 filters
- Max pooling layers
- Fully connected layer with 64 neurons
- Dropout rate: 0.3
- Sigmoid output
- 1,699,009 trainable parameters

### MobileNetV2

- Pretrained ImageNet feature extractor
- Frozen backbone
- Global average pooling
- Dropout rate: 0.3
- Sigmoid output
- 1,281 trainable parameters

## Training Configuration

- Framework: TensorFlow/Keras
- Environment: Google Colab
- Optimizer: Adam
- Learning rate: 0.001
- Batch size: 32
- Maximum epochs: 15
- Loss function: Binary cross-entropy
- Early stopping: Patience of 3 epochs

## Experimental Results

| Metric | Baseline CNN | MobileNetV2 |
|---|---:|---:|
| Test accuracy | 95.99% | 92.87% |
| Infection precision | 96.34% | 94.18% |
| Infection recall | 95.69% | 91.52% |
| Infection F1-score | 96.01% | 92.83% |

In this experiment, the baseline CNN outperformed frozen MobileNetV2 on all reported classification metrics.

However, MobileNetV2 required training substantially fewer parameters. The findings do not establish that CNNs trained from scratch are generally superior to transfer learning.

## How to Run

1. Open `Malaria_Deep_Learning_Project.ipynb` in Google Colab.
2. Select a GPU runtime if available.
3. Install the required Python dependencies if necessary.
4. Run the notebook cells sequentially.
5. The dataset will download automatically using TensorFlow Datasets.
6. Train and evaluate both models.
7. View the performance graphs, confusion matrices and comparison results.
8. Save the models and results to Google Drive if desired.

## Repository Contents

- `Malaria_Deep_Learning_Project.ipynb` — Complete implementation
- `results/` — Performance figures and experimental data
- `models/README.md` — Model information and reproduction instructions

## Limitations

The dataset was divided at the image level without verifying patient-independent separation. This creates a possible data leakage concern.

The transfer learning experiment uses a frozen MobileNetV2 feature extractor, without additional fine-tuning of the pretrained backbone.

The models are research demonstrations and are not validated for clinical diagnosis.

## Conclusion

The baseline CNN achieved 95.99% test accuracy and 95.69% recall for malaria-infected cells, outperforming the frozen MobileNetV2 classifier. The experiment demonstrates that model selection and training strategy strongly influence biomedical image classification performance.
