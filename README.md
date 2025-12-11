# Hotel Price Scraper

T
A Python web scraping tool that extracts hotel pricing data from multiple hotel booking websites and saves the information to a CSV file.

## 📋 Description

This project scrapes hotel information including names, locations, room types, and prices from two Dublin hotel booking websites:
- **DublinStays** (booking-hotels2.tiiny.site)
- **Luxe Haven** (hotel1.tiiny.site)

The scraped data is automatically saved to a CSV file and can be used for price comparison, analysis, or archival purposes.

## 🔧 Dependencies

- `requests` - For making HTTP requests to websites
- `beautifulsoup4` - For parsing HTML and extracting data
- `lxml` - HTML/XML parser for BeautifulSoup

## 💻 Usage

Run the scraper:
```bash
python scrape.py
```

The script will:
1. Scrape hotel data from both websites
2. Save all results to `hotel_prices.csv`
3. Display a formatted table of the scraped data in the terminal

### Output Format

The CSV file (`hotel_prices.csv`) contains the following columns:
- `Hotel` - Name of the hotel
- `Location` - Location/area in Dublin
- `Room_Type` - Description of room type and bed configuration
- `Price_Per_Night` - Nightly rate
- `Currency` - Currency code (EUR)
- `Date_Scraped` - Timestamp of when the data was collected

## 📊 Sample Output

```
Hotel                               Location                  Room Type                      Price/Night 
---------------------------------------------------------------------------------------------------------
Clayton Hotel Burlington Road      Ballsbridge, Dublin       Standard King Room • 1 king    €150        
The Chancery Hotel                  Dublin City Centre        Standard King Room • 1 queen   €229        
Beckett Locke                       Dublin City Centre        One-Bedroom Apartment • 1...   €200        
```

## 🛠️ How It Works

1. **HTTP Requests**: Uses the `requests` library with browser-like headers to fetch webpage content
2. **HTML Parsing**: BeautifulSoup parses the HTML and finds hotel card elements
3. **Data Extraction**: Extracts specific information from each hotel card using CSS class selectors
4. **Price Parsing**: Uses regex to extract numeric price values from various formats
5. **Data Storage**: Writes all extracted data to a CSV file with proper formatting
6. **Display**: Reads and displays the CSV data in a formatted table
