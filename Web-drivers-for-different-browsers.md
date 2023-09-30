## How to set headless browser?

```python
from selenium.webdriver.chrome.options import Options

# Set up option for Selenium's headless mode
chrome_options = Options()
chrome_options.add_argument("--window-size=1920,1080")
chrome_options.add_argument("--headless") # Enable headless mode
chrome_options.add_argument("user-agent=Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/87.0.4280.88 Safari/537.36")
```

# Chrome

```python
from selenium.webdriver.chrome.service import Service
from webdriver_manager.chrome import ChromeDriverManager

service = Service(ChromeDriverManager().install())
driver = webdriver.Chrome(
    service=service,
    options=chrome_options
)
```

# Brave

- Wait until stable chromium updated to version 117

```python
from selenium import webdriver
from selenium.webdriver.chrome.service import Service

chromedriver = "/usr/local/bin/chromedriver"

option = webdriver.ChromeOptions()

option.binary_location = '/Applications/Brave Browser.app/Contents/MacOS/Brave Browser'

service = Service(chromedriver)

driver = webdriver.Chrome(
    service=service,
    options=chrome_options
)

```

# Edge

```python
driver = webdriver.Edge(
    options=chrome_options
)
```