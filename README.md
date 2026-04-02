# IBM Appreciations Archive

This repository contains an archived view of IBM Recognition Portal data including appreciations and awards.

## 📁 Contents

- `index.html` - Interactive viewer for browsing your recognitions
- `appreciations_received_details.json` - Appreciations you received
- `appreciations_given_details.json` - Appreciations you gave
- `awards_received_details.json` - Awards you received
- `awards_given_details.json` - Awards you gave

## 🚀 How to View the Archive

### Option 1: Using Python (Recommended)

1. Open a terminal and navigate to this directory:
   ```bash
   cd /path/to/ibm-appreciations
   ```

2. Start a local web server:
   ```bash
   python3 -m http.server 8000
   ```

3. Open your browser and go to:
   ```
   http://localhost:8000/
   ```

4. To stop the server, press `Ctrl+C` in the terminal

### Option 2: Using Node.js

If you have Node.js installed:

1. Install a simple HTTP server globally (one-time setup):
   ```bash
   npm install -g http-server
   ```

2. Navigate to this directory and run:
   ```bash
   http-server -p 8000
   ```

3. Open your browser and go to:
   ```
   http://localhost:8000/
   ```

### Option 3: Direct File Opening (Limited Functionality)

You can also open `index.html` directly in your browser, but some features may not work due to browser security restrictions.

## 📊 Features

The interactive viewer allows you to:

- Browse all appreciations and awards in one place
- Filter by type (received/given, appreciations/awards)
- Search through comments and details
- View detailed information for each recognition
- Export data if needed

## 🔒 Privacy Note

This archive contains personal IBM recognition data. Keep it secure and do not share it publicly unless you've reviewed and are comfortable with the content.

---

**Last Updated:** April 2, 2026