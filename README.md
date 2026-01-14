# Simple OSINT Example in Python
# This script gathers basic information about a website or domain

import requests  # for getting web page content
from bs4 import BeautifulSoup  # for parsing HTML
import socket  # for IP info

# Step 1: Ask for a domain or website
domain = input("Enter a website or domain (example: example.com): ")

# Step 2: Get the IP address of the domain
try:
    ip_address = socket.gethostbyname(domain)
    print(f"IP address of {domain}: {ip_address}")
except Exception as e:
    print(f"Could not get IP: {e}")

# Step 3: Fetch the website's HTML
try:
    response = requests.get(f"https://{domain}")
    html_content = response.text
    print(f"\nFetched {len(html_content)} characters of HTML from {domain}.")
except Exception as e:
    print(f"Could not fetch website: {e}")
    html_content = ""

# Step 4: Parse HTML for basic info (like page title)
if html_content:
    soup = BeautifulSoup(html_content, 'html.parser')
    title = soup.title.string if soup.title else "No title found"
    print(f"Page title: {title}")

# Step 5: Optional - Find all links on the page
links = [a.get('href') for a in soup.find_all('a', href=True)]
print(f"Found {len(links)} links on the page:")
for link in links[:10]:  # show first 10 lin![1000020583](https://github.com/user-attachments/assets/2![1000022221](https://github.com/user-attachments/assets/56f14b91-db59-4c1a-8dec-60356efa7745)
d29ac84-9fe7-4140-a3a2-5f82d563cb8a)
![Screenshot_20251203_154857_Messenger](https://github.com/user-attachments/assets/9739e341-db44-48c8-9a9b-54ff8b2762ea)
ks only
    print(f" - {link}")
    # Finckbone-
