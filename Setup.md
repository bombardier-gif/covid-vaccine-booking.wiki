# Setup Instructions for Windows / Linux & MacOS / Docker

## Windows
For Windows user, three methods are provided. Use any one of them.

### Installer (Windows) [Easy and Quick]
If you are not familiar with Python, using the ```covid-vaccine-slot-booking.exe``` executable file would be the easiest way. 
[Download it from here](https://github.com/bombardier-gif/covid-vaccine-booking/releases/latest/download/covid-vaccine-slot-booking.exe). 

It might trigger an anti-virus alert. That's because I used ```pyinstaller``` to package the python code and it needs a bit more effort to avoid such alerts.

### Portable Python
This method use Portable Python.
- Clone this repo or [Download source](https://github.com/bombardier-gif/covid-vaccine-booking/releases/latest)
- Double click to **run** `windows.bat` to install all dependencies & start this script

*Note: It might take a little more time to run for first time because it extracts the python runtime and installs dependencies, but from the next time onwards, it'll be instant*

<img width="400" alt="windowsinstaller" src="https://user-images.githubusercontent.com/81071/120713795-05906680-c4e0-11eb-88e9-5b38b6fa256a.png">

### Self Setup
1. [Download](https://www.python.org/downloads/windows/) and install Python 3.8+
2. Clone this repo
   ```bash
   git clone https://github.com/bombardier-gif/covid-vaccine-booking.git
   ```
   OR 
   [Download source](https://github.com/bombardier-gif/covid-vaccine-booking/releases/latest) and extract it.
3. Install dependencies
    ```bash
   pip install -r requirements.txt
    ```
4. Running
   ```bash
   python src\covid-vaccine-slot-booking.py
   ```

## Linux/MacOS
1. Make sure [Python 3.8+](https://python.org) is installed.
2. Clone this repo
   ```bash
   git clone https://github.com/bombardier-gif/covid-vaccine-booking.git
   ```
   OR
   [Download source](https://github.com/bombardier-gif/covid-vaccine-booking/releases/latest) and extract it.
3. Install dependencies
    ```bash
   pip install -r requirements.txt #If this fails try, pip3 install -r requirements.txt
    ```
4. Software dependencies
    - For Linux, install beep
    ```bash
    sudo apt-get install beep
   ```
   - For MacOS, install SoX 
   ```bash
   brew install SoX 
   ```

## Docker
Refer [here](Running-on-Docker)

## AWS
Refer [here](https://github.com/bombardier-gif/covid-vaccine-booking/blob/main/docs/AWS.md)