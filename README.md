# QR Code Generator

A simple Python project that creates a QR code from a Google Drive link. Scan the QR code with a phone to open the file directly.

## Features

- Generates a QR code from any link (made for Google Drive links)
- Saves the QR code as a PNG image (`drive_qr.png`)
- Displays the QR code directly in the notebook output

## Technologies Used

- Python
- `qrcode` library (with Pillow)
- Jupyter Notebook

## Installation

Install the required library:

```bash
pip install qrcode[pil]
```

## How to Use

1. Open `qrcode.ipynb` in Jupyter Notebook, JupyterLab or Google Colab.
2. Replace the `drive_link` value with your own Google Drive link:

   ```python
   drive_link = "https://drive.google.com/file/d/YOUR_FILE_ID/view?usp=sharing"
   ```

3. Run all the cells.
4. The QR code is saved as `drive_qr.png` and shown in the notebook output.
5. Scan it with your phone camera to open the link.

## Sample Code

```python
import qrcode

drive_link = "https://drive.google.com/file/d/YOUR_FILE_ID/view?usp=sharing"

qr = qrcode.QRCode(
    version=None,
    error_correction=qrcode.constants.ERROR_CORRECT_M,
    box_size=3,
    border=2,
)
qr.add_data(drive_link)
qr.make(fit=True)

img = qr.make_image(fill_color="black", back_color="white")
img.save("drive_qr.png")
```

## Important Note

Set the Google Drive file's sharing to **Anyone with the link** (Viewer). Otherwise, people who scan the QR code will see an "access denied" page.

## Author

**Siva M**
