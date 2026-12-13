# Photo Clip

Send a photo from Safari on an iPhone to the Windows clipboard over a local network. Paste the image into an editor with **Ctrl+V**.

## Before you start

Use a trusted private network. The local server accepts uploads without a sign-in and writes to your PC clipboard. Do not expose it to the internet. Stop the server when you finish.

## Set up Windows

1. Install [Node.js](https://nodejs.org/) with npm. Windows PowerShell handles clipboard access.
2. Download or clone this repository and open the folder. Run [START.bat](START.bat) as a standard user. The first run installs dependencies.
3. Leave the console open and use the address printed there. Both devices must be on the same network.

## Send a photo

Open that address in Safari. Choose **Open Camera directly** or select a photo, then tap **Send to Clipboard**. Wait for confirmation and paste on Windows. Safari’s **Share → Add to Home Screen** saves a shortcut.

## Troubleshooting

- **Page unavailable** Check the displayed address, Wi-Fi network and private-network firewall settings. Guest networks may isolate devices.
- **Clipboard unchanged** Keep the server in your interactive Windows session and try a smaller image. The upload limit is 50 MiB.
- **Finished** Press Ctrl+C in the server window.

## Contributing

The upload handler and browser page are in [server.js](server.js). Use a synthetic test image and describe the browser, image format and expected clipboard result. Omit personal photos and network addresses.
