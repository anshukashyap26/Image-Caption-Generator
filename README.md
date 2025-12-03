# Image Caption Generator (ResNet50 + LSTM, Flickr30k-style)

This project implements an end‑to‑end **image captioning** pipeline using:

- **Visual encoder**: ResNet50 (pre‑trained on ImageNet, last layer removed)
- **Language decoder**: LSTM based sequence model
- **Dataset format**: Flickr8k / Flickr30k‑style caption files  
  (each line: `image_name.jpg#id\tcaption text...`)

You can adapt it to Flickr30k or similar datasets by placing your images and caption file
in the `data/` directory and updating the paths in `src/config.py`.
