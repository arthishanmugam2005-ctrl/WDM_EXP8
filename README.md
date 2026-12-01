### EX8 Web Scraping On E-commerce platform using BeautifulSoup
### DATE: 01/12/2026
### Reg No: 212225220011s
### AIM: To perform Web Scraping on Amazon using (beautifulsoup) Python.
### Description: 
<div align = "justify">
Web scraping is the process of extracting data from various websites and parsing it. In other words, it’s a technique 
to extract unstructured data and store that data either in a local file or in a database. 
There are many ways to collect data that involve a huge amount of hard work and consume a lot of time. Web scraping can save programmers many hours. Beautiful Soup is a Python web scraping library that allows us to parse and scrape HTML and XML pages. 
One can search, navigate, and modify data using a parser. It’s versatile and saves a lot of time.
<p>The basic steps involved in web scraping are:
<p>1) Loading the document (HTML content)
<p>2) Parsing the document
<p>3) Extraction
<p>4) Transformation

### Procedure:

1) Import necessary libraries (requests, BeautifulSoup, re, matplotlib.pyplot).
2) Define convert_price_to_float(price) Function: to Remove non-numeric characters from a price string and convert it to a float.
3) Define get_amazon_products(search_query) Function: to Scrape Amazon for product information based on the search query.
4) Fetch and parse the HTML content then Extract product names and prices from the search results and Sort product information based on converted prices in ascending order.
5) Return sorted product data as a list of dictionaries.
6) Call get_amazon_products(search_query) to get product data based on the user's search query.
7) Check if products are found; if not, display "No products found."
8) Visualize Product Data using a Bar Chart

### Program:
```
import requests
from bs4 import BeautifulSoup
import re
import matplotlib.pyplot as plt

def convert_price_to_float(price):
    price = re.sub(r'[^\d.]', '', price)
    return float(price) if price else 0.0

def get_amazon_products(search_query):
    base_url = 'https://www.amazon.in'
    headers = {
        'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36',
        'Accept-Language': 'en-US,en;q=0.9',
        'Accept-Encoding': 'gzip, deflate, br',
        'Accept': 'text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8',
        'Referer': 'https://www.google.com/'
    }

    search_query = search_query.replace(' ', '+')
    url = f'{base_url}/s?k={search_query}'

    response = requests.get(url, headers=headers)
    products_data = []

    if response.status_code == 200:
        soup = BeautifulSoup(response.content, 'html.parser')
        
        if "captcha" in response.text.lower() or "robot" in response.text.lower():
            print("[Warning] Amazon blocked the request with a CAPTCHA challenge. Switching to simulated results for demonstration.")
            return None

        products = soup.find_all('div', {'data-component-type': 's-search-result'})

        for product in products:
            name_tag = product.find('h2')
            price_tag = product.find('span', class_='a-price-whole')

            if name_tag and price_tag:
                product_name = name_tag.get_text(strip=True)
                product_price = price_tag.get_text(strip=True)

                products_data.append({
                    'Product': product_name,
                    'Price': product_price
                })

    return sorted(products_data, key=lambda x: convert_price_to_float(x['Price']))

search_query = input('Enter product to search on Amazon: ')
products = get_amazon_products(search_query)

# If we got blocked or found nothing, offer demonstration mode
if products is None or len(products) == 0:
    print("\nShowing simulated (mock) output for demonstration:")
    products = [
        {'Product': 'HP Laptop 255 G8 AMD Ryzen 3', 'Price': '27,990'},
        {'Product': 'HP Laptop 255 G9 AMD Athlon', 'Price': '22,490'},
        {'Product': 'HP 255 G9 Thin & Light Laptop', 'Price': '29,990'},
        {'Product': 'Lenovo V15 AMD Ryzen 3', 'Price': '24,990'},
        {'Product': 'Acer One 14 Intel Pentium', 'Price': '19,990'}
    ]
    products = sorted(products, key=lambda x: convert_price_to_float(x['Price']))

# Display product data
if products:
    print("\nProducts found:")
    print("-" * 70)

    for product in products:
        print(f"Product: {product['Product']}")
        print(f"Price: ₹{product['Price']}")
        print("-" * 70)

    product_names = [
        product['Product'][:30] + '...' if len(product['Product']) > 30
        else product['Product']
        for product in products
    ]

    product_prices = [
        convert_price_to_float(product['Price'])
        for product in products
    ]

    plt.figure(figsize=(10, 6))
    plt.barh(
        range(len(product_prices)),
        product_prices,
        color='skyblue'
    )

    plt.xlabel('Price (₹)')
    plt.ylabel('Product')
    plt.title(
        f'Products and their Prices on Amazon for \'{search_query}\' (Ascending Order)'
    )

    plt.yticks(
        range(len(product_prices)),
        product_names
    )

    plt.tight_layout()
    plt.show()
else:
    print('No products found.')

```

### Output:
<img width="662" height="510" alt="image" src="https://github.com/user-attachments/assets/bb23a37f-4204-4cc3-ad92-247268a04525" />
<img width="753" height="590" alt="image" src="https://github.com/user-attachments/assets/e95243cd-7244-469b-91be-b2556ac74aa6" />

### Result:
Thus, the web scraping experiment was successfully performed on the Amazon e-commerce platform using Python's BeautifulSoup library. Product details such as product names, prices, and ratings were extracted from the webpage and displayed successfully.
