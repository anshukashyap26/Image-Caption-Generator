# Image Caption Generator

A deep learning-based system that generates descriptive captions for images by combining computer vision + natural language processing.

Takes image as input and generates caption accordingly using a hybrid CNN-LSTM model. Achieved 95–98% accuracy during validation. 

Anshu Kashyap Resume new

🚀 Tech Stack

Deep Learning: CNN + LSTM, InceptionV3 pretrained model

Dataset: Flickr_30k

Languages & Tools: Python, Google Colab, Git, VS Code 

Anshu Kashyap Resume new

Libraries: TensorFlow/Keras, NumPy, Pandas, Matplotlib

🧠 How It Works
Component	Description
Encoder	InceptionV3 extracts 1000+ high-level visual features from images 

Anshu Kashyap Resume new


Decoder	LSTM generates captions word-by-word
Training Objective	Predict next word given image features + previous words
Accuracy	95–98% caption generation accuracy 

Anshu Kashyap Resume new

This hybrid encoder-decoder architecture allows the model to understand visual elements and describe them in human-like sentences.

⚙️ Setup & Training Instructions

1️⃣ Install dependencies

pip install -r requirements.txt


2️⃣ Prepare dataset
Download Flickr30k → place images in:

data/images/
data/captions/captions.txt


3️⃣ Run preprocessing → feature extraction → sequence creation

python -m src.prepare_captions
python -m src.extract_features
python -m src.create_sequences


4️⃣ Train model

python -m src.train_model


5️⃣ Generate captions for new images

python -m src.generate_caption path/to/image.jpg
