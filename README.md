# Code-based Text Drop

Code-based Text Drop is a simple static web application that allows you to send text from one computer to another using a shared code and passphrase. It does not rely on email, USB drives, or messaging apps. Instead, it uses client side encryption and a lightweight cloud database to store encrypted text that can only be decrypted with the correct passphrase.

## Features

- Paste text on one computer and retrieve it on another
- Use a shared code to locate the message
- Use a passphrase to encrypt and decrypt the message
- End to end encryption performed entirely in the browser
- Option to delete the message after the first successful read
- Option to allow or prevent overwriting of existing codes
- Works on any static hosting service such as GitHub Pages or Netlify

## How it works

1. The sender enters a code, a passphrase, and the text they want to share.
2. The text is encrypted in the browser using AES GCM with a key derived from the passphrase.
3. The encrypted data is stored in a Firebase Realtime Database under the chosen code.
4. The recipient opens the same page, enters the same code and passphrase, and retrieves the text.
5. If "delete after read" is enabled, the message is removed once it is successfully decrypted.

## Setup

1. Create a Firebase project and enable Realtime Database in test mode.
2. Add a Web app to the project and copy the Firebase configuration object.
3. Replace the placeholder configuration in the HTML file with your Firebase configuration.
4. Host the HTML file on GitHub Pages, Netlify, or any other static hosting service.
5. Access the page from any browser to send and receive text.

## Usage

- On Computer A:
  - Enter a code such as `maple-owl-47`
  - Enter a passphrase
  - Paste or type the text
  - Click Send

- On Computer B:
  - Open the same page
  - Enter the same code and passphrase
  - Click Receive
  - Copy the text

## Security Notes

- Only encrypted text is stored in the database. Without the passphrase, the data cannot be read.
- The code is used to locate the message. The passphrase is required to decrypt it.
- If two users choose the same code, the later one will overwrite the earlier unless overwrite is disabled.
- Internet access is required on both computers.

## License

This project is released under the MIT License. You are free to use, modify, and distribute it.
