# Simple Web Scraping App

A Python-based web scraping application that extracts course information from Simplilearn's PMP certification training page and saves the data to a CSV file.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Output](#output)
- [Technical Details](#technical-details)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

## 🔍 Overview

This web scraping application demonstrates basic web scraping techniques using Python. It targets the Simplilearn PMP certification training page to extract course titles and organizes the data in a structured format for analysis.

**Target URL:** `https://www.simplilearn.com/project-management/pmp-certification-training`

## ✨ Features

- **Web Scraping**: Extracts course titles from web pages using BeautifulSoup
- **Data Processing**: Processes scraped data using pandas
- **CSV Export**: Saves extracted data to CSV format for easy analysis
- **Error Handling**: Includes basic status code checking
- **User-Agent Spoofing**: Uses proper headers to avoid being blocked

## 📦 Requirements

- Python 3.6+
- Required Python packages:
  - `requests` - For making HTTP requests
  - `beautifulsoup4` - For parsing HTML content
  - `pandas` - For data manipulation and CSV export
  - `numpy` - For numerical operations

## 🚀 Installation

1. **Clone or download the project**:
   ```bash
   git clone <repository-url>
   cd simple-web-scraping
   ```

2. **Install required packages**:
   ```bash
   pip install requests beautifulsoup4 pandas numpy
   ```

   Or using requirements file (if available):
   ```bash
   pip install -r requirements.txt
   ```

3. **Launch Jupyter Notebook**:
   ```bash
   jupyter notebook
   ```

## 💻 Usage

1. **Open the notebook**:
   - Launch Jupyter Notebook
   - Open `web_scraping.ipynb`

2. **Run the cells**:
   - Execute each cell in order
   - The script will:
     - Import required libraries
     - Set up the target URL and headers
     - Send a GET request to the website
     - Parse the HTML content
     - Extract course titles
     - Save data to `simplilearn.csv`
     - Display the extracted data

3. **View results**:
   - Check the generated `simplilearn.csv` file
   - View data in the notebook output

## 📁 Project Structure

```
simple-web-scraping/
│
├── web_scraping.ipynb    # Main Jupyter notebook
├── simplilearn.csv       # Output CSV file (generated after running)
└── README.md            # Project documentation
```

## 📊 Output

The application generates a CSV file (`simplilearn.csv`) with the following structure:

| Column | Description |
|--------|-------------|
| course data | Course titles extracted from the webpage |

Example output:
```csv
course data
"Course Title 1"
"Course Title 2"
"Course Title 3"
...
```

## 🔧 Technical Details

### Web Scraping Process

1. **HTTP Request**: Sends a GET request with proper User-Agent headers
2. **HTML Parsing**: Uses BeautifulSoup to parse the HTML content
3. **Data Extraction**: Finds all `<h2>` tags and extracts text content
4. **Data Processing**: Cleans and structures the extracted data
5. **Export**: Saves data to CSV format using pandas

### Headers Configuration

The application uses the following User-Agent string to avoid being blocked:
```python
headers = {
    "User-Agent": "Mozilla/5.0 (Macintosh: Intel MAc 0S X 10_15_7) ApplewebKit/537.36 (KHTML, like Gecko) Chrome/92.0.4515.159 safari/537.36"
}
```

### Error Handling

- Checks HTTP response status code (200 = success)
- Validates if course data was extracted successfully
- Provides feedback messages for success/failure scenarios

## 🔧 Troubleshooting

### Common Issues

1. **Module Import Errors**:
   ```bash
   pip install requests beautifulsoup4 pandas numpy
   ```

2. **Empty CSV File**:
   - Website structure may have changed
   - Check if the target elements still exist
   - Verify internet connection

3. **Request Blocked**:
   - The website may be blocking requests
   - Try updating the User-Agent string
   - Consider adding delays between requests

4. **Permission Errors**:
   - Ensure write permissions in the project directory
   - Close any open CSV files before running

### Debugging Tips

- Check the response status code
- Print the HTML content to verify structure
- Inspect the website's HTML elements using browser developer tools
- Test with different User-Agent strings if blocked

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Commit your changes (`git commit -am 'Add new feature'`)
4. Push to the branch (`git push origin feature/improvement`)
5. Create a Pull Request

## ⚖️ License

This project is for educational purposes. Please respect the target website's robots.txt and terms of service.

## ⚠️ Disclaimer

- This tool is for educational purposes only
- Always respect website terms of service and robots.txt
- Be mindful of rate limiting and don't overload servers
- Some websites may block automated requests

## 📞 Support

For questions or issues:
- Check the troubleshooting section
- Review the code comments in the notebook
- Ensure all dependencies are properly installed

---

**Note**: This is a basic web scraping example. For production use, consider implementing more robust error handling, rate limiting, and compliance with website policies.