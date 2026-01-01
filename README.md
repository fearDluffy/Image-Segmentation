🚀 U-Net Semantic Segmentation with PyTorch






This project implements U-Net, a powerful convolutional neural network for semantic image segmentation, using PyTorch.
The model is trained and evaluated on the Carvana Image Masking Challenge dataset.

🧠 Project Overview

Semantic segmentation assigns a class label to every pixel in an image.
U-Net is especially effective for tasks such as:

🚗 Object segmentation

🏥 Medical image segmentation

🧍 Portrait/background separation

🌍 Disaster & satellite image analysis

This implementation supports:

High-resolution images

Mixed precision training (AMP)

GPU acceleration

Docker-based execution

🏗️ Model Architecture

Encoder–decoder structure

Skip connections for spatial detail preservation

Fully convolutional design

Dice loss optimization

📄 Original Paper:
U-Net: Convolutional Networks for Biomedical Image Segmentation

⚡ Quick Start
🔹 Without Docker

Install CUDA
https://developer.nvidia.com/cuda-downloads

Install PyTorch
https://pytorch.org/get-started/locally/

Install dependencies

pip install -r requirements.txt


Download dataset & train

bash scripts/download_data.sh
python train.py --amp

🔹 With Docker (Recommended)
docker run -it --rm --shm-size=8g --ulimit memlock=-1 --gpus all milesial/unet


Then run:

bash scripts/download_data.sh
python train.py --amp

🏋️ Training
python train.py --epochs 20 --batch-size 4 --learning-rate 0.0001 --amp

Training Options

--epochs → number of epochs

--batch-size → batch size

--learning-rate → optimizer learning rate

--scale → image downscaling factor

--amp → enable mixed precision

🔍 Prediction

Predict a single image:

python predict.py -i image.jpg -o mask.jpg


Predict multiple images with visualization:

python predict.py -i img1.jpg img2.jpg --viz --no-save

📊 Performance

Trained on 5,000 images

Achieved Dice Score: 0.988

Tested on 100,000+ images

📦 Dataset

Source: Kaggle – Carvana Image Masking Challenge
https://www.kaggle.com/c/carvana-image-masking-challenge

Dataset structure:

data/
├── imgs/
└── masks/

🔗 Pretrained Model
net = torch.hub.load(
    'milesial/Pytorch-UNet',
    'unet_carvana',
    pretrained=True,
    scale=0.5
)

📈 Experiment Tracking

Training can be monitored using Weights & Biases (W&B):

Loss curves

Validation metrics

Predicted masks

Gradient analysis

🧩 Custom Dataset Support

You can use your own dataset by updating:

utils/data_loading.py

👤 Author

Ankit Kumar
B.Tech CSE | Deep Learning | PyTorch
GitHub: https://github.com/your-username

🙌 Credits

This project is inspired by:
🔗 https://github.com/milesial/Pytorch-UNet

Modified, trained, and documented for educational & portfolio purposes.