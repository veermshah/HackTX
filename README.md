# Pantry Chef

Built at HackTX 2023. Point your camera at grocery barcodes and Pantry Chef adds the items to your pantry, then suggests recipes you can make with what you already have.

## Built with

- Streamlit for the interface
- OpenCV and pyzbar to read barcodes from the camera
- A barcode lookup API for product names
- OpenAI API for recipe suggestions

## Run it

```
pip install -r requirements.txt
streamlit run final.py
```

[Devpost](https://devpost.com/software/pantry-chef-npzkqa)
