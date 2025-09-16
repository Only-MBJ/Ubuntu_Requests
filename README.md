# Ubuntu_Requests

This repository contains a Python script that downloads images from the web and saves them in a local folder.  
The project was designed around the **Ubuntu principles** of *Community, Respect, Sharing, and Practicality*.

---

## 📌 Script Overview
The script:
- Prompts the user for an image URL  
- Downloads the image using the `requests` library  
- Creates a directory called **Fetched_Images** (if it doesn’t already exist)  
- Extracts the filename from the URL or generates one if not available  
- Saves the image in binary mode  
- Handles HTTP and connection errors gracefully  

---

## 🛠 Requirements
- Python 3.7+  
- [requests](https://pypi.org/project/requests/) library  

Install `requests` if you don’t have it:
```bash
pip install requests
