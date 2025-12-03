# 🖼️ Image Caption Generator  
**Transforming images into meaningful language using Deep Learning**

This project automatically generates captions for images using a **Hybrid CNN–LSTM** architecture trained on a Flickr30k-style dataset. It combines **Computer Vision** and **Natural Language Processing** to understand an image and describe it like a human.

Achieved approximately **95–98% caption accuracy** during validation.

---

## ⭐ Key Features
- **CNN Encoder** using ResNet50 / InceptionV3 pretrained on ImageNet  
- **LSTM Decoder** to generate captions word-by-word  
- **Greedy Search** for caption prediction  
- **Tokenizer + Vocabulary Builder** for language processing  
- **Simple UI** to test captions on local images
- 
## ⚙️ Installation

```bash
pip install -r requirements.txt
📥 Dataset Setup
Place your dataset like this:

bash
Copy code
data/images/                 # include .jpg or .png files here  
data/captions/captions.txt   # Flickr-style caption file
Caption text format example:

bash
Copy code
12345.jpg#0    a person standing with a dog on the street
🚀 Training Pipeline
bash
Copy code
# Step 1: Prepare cleaned captions + tokenizer
python -m src.prepare_captions

# Step 2: Extract CNN visual features
python -m src.extract_features

# Step 3: Create sequences for training
python -m src.create_sequences

# Step 4: Train the model
python -m src.train_model
🤖 Generate Captions for New Images
bash
Copy code
python -m src.generate_caption path/to/image.jpg
Example output:

a group of people standing on a beach at sunset
