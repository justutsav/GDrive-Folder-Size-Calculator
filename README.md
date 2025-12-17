# Google Drive Folder Size Calculator

A simple, effective Python script to calculate the size of any Google Drive folder (or file) and count the total number of nested files and folders.

This tool uses the **Google Drive API v3** to recursively traverse folders, summing up file sizes to give you an accurate total—something the Google Drive web interface does not provide native support for.

## Features

-   **Calculate Folder Size**: Get the total size of any folder in GB/MB.
-   **Recursive Counting**: Counts total files and sub-folders deep within the directory tree.
-   **Terminal Interface**: Simple command-line usage.
-   **Automatic Authentication**: Handles OAuth2 login flows automatically.

## Prerequisites

-   Python 3.x installed.
-   A Google Cloud Project with **Google Drive API** enabled.

## Installation

1.  **Clone the repository**:
    ```bash
    git clone https://github.com/justutsav/GDrive-Folder-Size-Calculator.git
    cd GDrive-Folder-Size-Calculator
    ```

2.  **Install dependencies**:
    ```bash
    pip install -r requirements.txt
    ```

## Configuration (Important)

To use this script, you need to provide your own Google Drive API credentials.

### Step 1: Get `credentials.json`
1.  Go to the [Google Cloud Console](https://console.cloud.google.com/).
2.  Create a new project.
3.  Search for and enable the **Google Drive API**.
4.  Go to **APIs & Services > Credentials**.
5.  Create Credentials -> **OAuth Client ID** -> **Desktop App**.
6.  Download the JSON file, rename it to `credentials.json`, and place it in the project root folder.

### Step 2: Configure OAuth Consent Screen (Critical)
If your app is in "Testing" mode (which is default):
1.  Go to **APIs & Services > OAuth consent screen**.
2.  Scroll down to **Test users**.
3.  Click **+ ADD USERS** and enter your Google email address.
4.  **Save**.
    > **Note**: If you skip this, you will get a `403: Access Forbidden` error.

## Usage

1.  Run the script:
    ```bash
    python gdrive_calculator.py
    ```

2.  **First Run**:
    -   A browser window will open asking you to sign in.
    -   Click **Advanced -> Go to (App Name) (unsafe)** if you see a warning (this is normal for personal unverified apps).
    -   Grant the requested permissions.

3.  **Calculate**:
    -   Paste the **Link** or **File ID** of the Google Drive folder you want to analyze.
    -   Wait for the calculation to finish.

**Example Output:**
```text
Name: Project Backup
Size: 12.50GB
Type: Folder
Bytes: 13421772800
Files: 1542
Folders: 120
```

## Troubleshooting

-   **'Google hasn't verified this app'**: Click "Advanced" and then "Go to ... (unsafe)". This appears because you are using your own private API credentials.
-   **403 Forbidden**: You forgot to add your email to the **Test Users** list in the Google Cloud Console.
