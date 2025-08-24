
### **QR Code Generator**

This is a simple QR code generator built with Python and the Tkinter library. The application allows you to generate a QR code from any text or URL you input and save it as a PNG image file.

### **Features**

  * **Generate** QR codes from text or URLs.
  * **Save** the generated QR code as a PNG file.
  * **Simple** graphical user interface.

### **Requirements**

  * **Python 3.x**
  * **Tkinter** (usually included with Python)
  * **qrcode** library: You can install this by running `pip install qrcode`.

### **How to Use**

1.  Run the `qr.py` file from your terminal:
    ```bash
    python3 qr.py
    ```
2.  In the application window, enter your desired text or URL into the input box.
3.  Click the **"Generate QR Code"** button.
4.  Once the QR code is generated, the **"Save QR Code"** button will become active. Click it to save the image.
5.  Choose a location and filename for your `.png` file in the dialog box that appears.

### **Code Overview**

The program is structured around the `QRCodeGenerator` class, which handles the user interface and core logic:

  * The `__init__` method sets up the main window and all the widgets (labels, entry box, and buttons).
  * The `generate_qr_code` method creates the QR code using the `qrcode` library based on the user's input.
  * The `save_qr_code` method uses a file dialog to let you choose where to save the generated image.