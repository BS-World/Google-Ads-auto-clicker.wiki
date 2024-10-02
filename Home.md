

# Google Ads Auto Clicker Wiki

## Table of Contents
1. [Introduction](#introduction)
2. [Features](#features)
3. [Installation](#installation)
    - [Prerequisites](#prerequisites)
    - [Step-by-Step Installation](#step-by-step-installation)
4. [Usage](#usage)
    - [Configuration](#configuration)
    - [Running the Script](#running-the-script)
5. [Technical Details](#technical-details)
6. [Contributing](#contributing)
7. [License](#license)
8. [Contact](#contact)

---

## Introduction
The Google Ads Auto Clicker is an automated browsing tool that interacts with advertisements on a specified YouTube channel. Built with Python and Selenium, this project simulates user behavior by navigating web pages, clicking ads, and scrolling through content, thus providing insights into advertisement interactions.

## Features
- **Automated Browsing**: Efficiently visits a specified YouTube channel multiple times.
- **Ad Interaction**: Identifies and interacts with Google Ads embedded within iframes.
- **Random User-Agent Selection**: Mimics various browsers to reduce detection risk.
- **Multi-threading Support**: Simulates multiple concurrent visitors for increased traffic generation.
- **Smooth Scrolling**: Automatically scrolls down the page to load additional advertisements.

## Installation

### Prerequisites
- **Python**: Ensure you have Python 3.x installed on your system.
- **Selenium**: The project requires the Selenium library for web automation.
- **Microsoft Edge**: Install the Microsoft Edge browser.
- **WebDriver**: Download the appropriate version of the Edge WebDriver that matches your browser version.

### Step-by-Step Installation
1. **Clone the Repository**:
   ```bash
   git clone https://github.com/BS-World/Google-Ads-auto-clicker.git
   cd Google-Ads-auto-clicker
   ```

2. **Install Dependencies**:
   Use pip to install the required packages. It’s recommended to set up a virtual environment.
   ```bash
   pip install selenium
   ```

3. **Download Microsoft Edge WebDriver**:
   - Download the WebDriver from the [Microsoft Edge Developer site](https://developer.microsoft.com/en-us/microsoft-edge/tools/webdriver/).
   - Place `msedgedriver.exe` in a directory of your choice (e.g., `D:/Driver_Notes/`).

## Usage

### Configuration
Before running the script, ensure to configure the following settings:
- **Update the WebDriver Path**: Modify the `EDGE_DRIVER_PATH` variable in the script to point to the location of your `msedgedriver.exe`.
- **Target URLs**: Modify the `urls` list in the script to include the YouTube channels you wish to target.
- **User-Agents**: Adjust the `user_agents` list as necessary to include different browser strings.

### Running the Script
To execute the script, run the following command:
```bash
python auto_clicker.py
```

## Technical Details
- The script utilizes the Selenium WebDriver to control the Edge browser.
- It employs multi-threading using Python’s `concurrent.futures.ThreadPoolExecutor` to simulate multiple users.
- Random waits are included to mimic human-like behavior and reduce detection risks.

## Contributing
Contributions are welcome! If you have ideas for new features or improvements:
1. Fork the repository.
2. Create a new branch for your feature.
3. Submit a pull request with a clear description of your changes.

## License
This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for more information.

## Contact
For inquiries or feedback, please contact:  
Bhanupratap Biswas
bhanubiswas98@gmail.com
[[GitHub Profile Link]](https://github.com/BS-World)

---
