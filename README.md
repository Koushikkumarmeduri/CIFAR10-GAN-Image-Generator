# CIFAR-10 GAN Image Generator

## Project Overview
A Deep Convolutional Generative Adversarial Network (DCGAN) built using TensorFlow to generate synthetic images inspired by the CIFAR-10 dataset.

## Technologies Used
- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Google Colab
- NVIDIA T4 GPU

## Dataset
CIFAR-10 dataset containing 50,000 training images and 10,000 testing images across 10 object classes.

## Model Architecture
- Generator: Converts random noise into synthetic images.
- Discriminator: Distinguishes real images from generated images.
- Binary Cross-Entropy Loss
- Adam Optimizer
- Batch Normalization and LeakyReLU

## Training
- Epochs: 50
- Batch Size: 128
- Image Dimensions: 32 × 32 × 3

## Results
- Generated 100 synthetic images.
- Visualized generated samples in a 5 × 5 grid.
- Saved trained Generator and Discriminator models.

## Model Files
- `cifar10_gan_generator.keras`
- `cifar10_gan_discriminator.keras`

## Future Improvements
- Improve image clarity and quality.
- Experiment with improved DCGAN architectures.
- Train for more epochs and evaluate generated images.
## Generated Images

![GAN Generated Images](generated_images.png)
