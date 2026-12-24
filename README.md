# Divar Selenium Scraper

A Python script that scrapes real estate ads from [Divar](https://www.divar.ir) using Selenium.  
It applies price and area filters and saves the ad titles and prices to a text file.

## Features
- Opens Divar and navigates to the real estate category
- Applies min/max price filters (1,000,000,000,000 to 3,000,000,000,000)
- Applies min/max area filters via dropdowns
- Scrolls through the ad list and collects titles and prices
- Saves results to `information.txt`

## Requirements
- Python 3.x
- Selenium
- Google Chrome + ChromeDriver

Install dependencies:
```bash
pip install selenium
