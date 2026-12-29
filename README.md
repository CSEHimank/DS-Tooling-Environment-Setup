# DS-Tooling-Environment-Setup
Establish environment containing pandas,numpy,scipy and scikit-learn libraries 
python -m venv ds_env
# On Windows:
ds_env\Scripts\activate
# On Mac/Linux:
source ds_env/bin/activate

pip install pandas numpy scipy scikit-learn

import pandas as pd
import numpy as np
import scipy
import sklearn

print("Pandas:", pd.__version__)
print("NumPy:", np.__version__)
print("SciPy:", scipy.__version__)
print("Scikit-Learn:", sklearn.__version__)
pip install beautifulsoup4 requests

import requests
from bs4 import BeautifulSoup
import pandas as pd

url = "https://wikipedia.org"
headers = {"User-Agent": "Mozilla/5.0"}
response = requests.get(url, headers=headers)
soup = BeautifulSoup(response.text, "html.parser")

table = soup.find("table", {"class": "wikitable"})
rows = []
for tr in table.find_all("tr"):
    cells = [td.get_text(strip=True) for td in tr.find_all(["td", "th"])]
    if cells:
        rows.append(cells)

df = pd.DataFrame(rows[1:], columns=rows[0])
print(df.head())
df.to_csv("scraped_table.csv", index=False)
