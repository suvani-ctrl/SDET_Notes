*Python and Pytest Fundamentals**

## **44. What is Pytest?**

Pytest is a Python testing framework used to discover, organize, execute, and verify automated test cases.

It provides functionality for assertions, test setup and cleanup, test data management, and execution results.

## **45. What is a Function?**

A function is a reusable block of code designed to perform a specific task. In Python, functions are defined using the `def` keyword.

```
def calculate_price(price, discount):    return price - (price * discount / 100)
```

Parameters allow a function to receive information, and the `return` keyword sends the calculated result back to the caller.

## **46. What is an Assertion?**

An assertion is an instruction that verifies whether a condition is true. If the condition is true, execution continues. If the condition is false, Python raises an `AssertionError`.

```
assert 2 + 3 == 5
```

Assertions are used in automated testing to compare actual results against expected results.

## **47. Writing a Pytest Test Case**

Pytest automatically discovers test files and functions that follow its naming conventions, such as files and functions beginning with `test_`.

```
def test_addition():    actual = 2 + 3    expected = 5    assert actual == expected
```

The test passes when the actual result matches the expected result.

## **48. Application Code vs. Test Code**

Application code contains the actual functionality developed for customers. Test code verifies whether that functionality behaves correctly.

**Application code —&#x20;**`dealership.py`

```
def calculate_price(price, discount):    return price - (price * discount / 100)
```

**Test code —&#x20;**`test_dealership.py`

```
from dealership import calculate_pricedef test_discount():    assert calculate_price(20000, 10) == 18000def test_no_discount():    assert calculate_price(15000, 0) == 15000
```

Testing the actual application function with different inputs helps identify defects in its implementation.

## **49. What is a Fixture?**

A fixture is a reusable mechanism in Pytest used to provide test resources and manage setup and cleanup activities.

The `pytest-playwright` plugin provides a built-in `page` fixture that creates a browser page for the test and handles its cleanup.

```
def test_website(page):    page.goto("https://example.com")
```

Selenium can also use Pytest fixtures to manage browser initialization and cleanup.

# **Practical Browser Automation**

## **50. What is a Locator?**

A locator is a mechanism used to identify an element on a webpage so that automation tools can interact with it.

Elements can be identified using IDs, CSS selectors, XPath, visible text, accessible roles, labels, and other attributes.

**Selenium:**

```
driver.find_element(By.ID, "username")
```

**Playwright:**

```
page.locator("#username")
```

## **51. Selenium Login Automation**

```
from selenium import webdriverfrom selenium.webdriver.common.by import Byfrom selenium.webdriver.support.ui import WebDriverWaitfrom selenium.webdriver.support import expected_conditions as ECdef test_login():    driver = webdriver.Chrome()    try:        driver.get(            "https://the-internet.herokuapp.com/login"        )        driver.find_element(            By.ID, "username"        ).send_keys("tomsmith")        driver.find_element(            By.ID, "password"        ).send_keys("SuperSecretPassword!")        driver.find_element(            By.CSS_SELECTOR, "button[type='submit']"        ).click()        message = WebDriverWait(driver, 10).until(
```

## **52. Playwright Login Automation**

```
from playwright.sync_api import expectdef test_login(page):    page.goto(        "https://the-internet.herokuapp.com/login"    )    page.locator("#username").fill("tomsmith")    page.locator("#password").fill(        "SuperSecretPassword!"    )    page.get_by_role("button", name="Login").click()    expect(page.locator("#flash")).to_contain_text(        "You logged into a secure area!"    )
```

Both tests verify the same login functionality. Playwright uses its built-in waiting mechanisms and the Pytest page fixture to simplify the implementation.

## **53. Common Selenium and Playwright Methods**

| Operation       | Selenium            | Playwright             |
| --------------- | ------------------- | ---------------------- |
| Open website    | `driver.get()`      | `page.goto()`          |
| Locate element  | `find_element()`    | `locator()`            |
| Enter text      | `send_keys()`       | `fill()`               |
| Click element   | `click()`           | `click()`              |
| Retrieve text   | `.text`             | `inner_text()`         |
| Verify result   | `assert`            | `expect()` or `assert` |
| Take screenshot | `save_screenshot()` | `screenshot()`         |
| Refresh page    | `refresh()`         | `reload()`             |
| Navigate back   | `back()`            | `go_back()`            |

## **54. Installation and Execution**

Install Pytest:

```
pip install pytest
```

Install Selenium:

```
pip install selenium
```

Install Playwright with its Pytest plugin:

```
pip install pytest-playwright
playwright install chromium
```

Run all discovered tests:

```
pytest
```

Run tests with detailed output:

```
pytest -v
```

Run a specific test file:

```
pytest test_login.py -v
```

Run Playwright tests with a visible browser:

```
pytest --headed -v