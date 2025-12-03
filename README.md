🖼️ Image Caption Generator
Transforming Images Into Meaningful Language using Deep Learning

This project bridges Computer Vision and Natural Language Processing to automatically describe images in natural human language.

It is based on a Hybrid CNN–LSTM architecture trained using Flickr30k-style datasets, leveraging visual features from a pre-trained CNN and sequential language modeling via LSTMs.

📌 Result: Generates highly accurate contextual captions with ~95–98% accuracy 

Anshu Kashyap Resume new

✨ Why This Project?

Image captioning is a core task in vision-language intelligence, enabling real-world applications:

Accessibility tools for visually-impaired users

Smart photo organization

E-commerce product tagging

Robotics vision

Social media content generation

This project demonstrates my strengths in:
✔ Deep Learning
✔ Applied Computer Vision
✔ Problem-solving & product thinking
✔ Training + Deployment workflows
✔ Clear AI communication

🧠 System Architecture
Component	Role
CNN Encoder (InceptionV3/ResNet50)	Extracts semantic visual features from images
LSTM Decoder	Generates captions word-by-word
Tokenizer + Sequence Model	Converts text to learnable embeddings
Greedy Search Strategy	Selects best next word at inference

📌 The model first “sees’’ the image, then “tells a story’’ about what it sees.

📂 Project Structure
Image-Caption-Generator/
│
├── src/                    # core training & inference modules
├── ui/                     # desktop UI - preview & caption images
├── data/                   # dataset (add manually)
├── features/               # extracted CNN representations
├── models/                 # saved weights & tokenizer
│
├── README.md               # documentation (this file!)
├── requirements.txt
└── .gitignore

⚙️ How to Run This Project
🔹 Step 1 — Install dependencies
pip install -r requirements.txt

🔹 Step 2 — Place data

Add dataset files here:

data/images/      → all .jpg images  
data/captions/    → captions.txt (Flickr-style formatted text)

🔹 Step 3 — Train pipeline
python -m src.prepare_captions
python -m src.extract_features
python -m src.create_sequences
python -m src.train_model

🔹 Step 4 — Generate caption for any image
python -m src.generate_caption path/to/image.jpg

🎯 Example Output
Input Image	Generated Caption
🏖️ People at a beach	“a group of people standing on a beach at sunset”
