*Selenium and Playwright Architecture**

## **28. What is a Library?**

A library is a collection of reusable code that provides predefined functionality. Instead of writing everything from scratch, programmers can import a library and use the functionality it already provides.

Selenium and Playwright provide Python libraries containing methods for interacting with web browsers.

## **29. What is a Protocol?**

A protocol is a set of agreed-upon rules that defines how two software systems communicate with each other. It specifies how instructions are sent, understood, processed, and responded to.

HTTP, WebDriver, and CDP are examples of communication protocols.

## **30. What is WebDriver?**

WebDriver is a standardized interface and communication protocol that allows external programs to control web browsers.

It defines common browser automation commands, such as opening a website, locating an element, clicking a button, and entering text.

Browser-specific driver programs implement the WebDriver standard.

| Browser | Driver       |
| ------- | ------------ |
| Chrome  | ChromeDriver |
| Firefox | GeckoDriver  |
| Edge    | EdgeDriver   |
| Safari  | SafariDriver |

## **31. Selenium Architecture**

When we write a Selenium instruction in Python, the Selenium library converts that instruction into a WebDriver command. The command is sent to the browser driver, typically through HTTP. The browser driver communicates with the browser and performs the requested operation.

**Python Code**

**Selenium Library**

HTTP / WebDriver Protocol

**ChromeDriver**

Browser communication protocol

**Chrome Browser**

For example, when we execute the following instruction:

```
driver.get("https://example.com")
```

Selenium generates a WebDriver request similar to:

```
POST /session/abc123/url
```

ChromeDriver receives the request and instructs Chrome to navigate to the specified website.

## **32. Playwright Architecture**

Playwright comes with its own automation driver. When we write a Python instruction, the Playwright Python library communicates with the Playwright driver, which then communicates with the browser using the appropriate browser-specific protocol.

Unlike Selenium, Playwright does not require a separate WebDriver implementation such as ChromeDriver.

**Python Code**

**Playwright Python Library**

Playwright Protocol

**Playwright Driver**

Node.js-based implementation

Chrome DevTools Protocol (CDP)


**Chromium Browser**

## **33. What is CDP?**

CDP stands for Chrome DevTools Protocol. It is a communication protocol that allows external programs to inspect, monitor, and control Chromium-based browsers.

Through CDP, automation tools can perform browser actions, execute JavaScript, monitor network requests, inspect webpage elements, and receive browser events.

Both Playwright and ChromeDriver use CDP for browser automation operations.

## **34. What is a Browser Engine?**

A browser engine is the underlying technology responsible for processing web content and rendering webpages on the screen.

Different browsers can share the same underlying browser technology. Chrome and Edge are both Chromium-based browsers.

| Browser | Underlying technology | Playwright communication protocol |
| ------- | --------------------- | --------------------------------- |
| Chrome  | Chromium / Blink      | CDP                               |
| Edge    | Chromium / Blink      | CDP                               |
| Firefox | Gecko                 | Juggler                           |
| Safari  | WebKit                | WebKit-specific protocol          |

Playwright uses customized Firefox and WebKit builds. It does not automate the actual Safari browser.

## **35. What is Abstraction?**

Abstraction is the concept of hiding complex internal implementation details behind a simple interface.

Playwright handles different browser communication protocols internally. As testers, we can use the same instruction regardless of the supported browser we are testing.

```
page.goto("https://example.com")
```

We do not need to understand or manually implement the underlying communication protocol to use this method.

## **36. Request-Response and Event-Driven Communication**

Request-response communication occurs when one system sends a request and waits for another system to return a response.

Event-driven communication allows a system to receive notifications when something happens, such as a network response arriving, a browser tab opening, or a file download starting.

Traditional WebDriver primarily uses request-response communication. Playwright supports commands and browser events through its communication architecture. Modern Selenium also supports event-driven communication through WebDriver BiDi.
