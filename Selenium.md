# Selenium
 
### Selenium Webdriver
 
[https://www.lambdatest.com/software-testing-questions/what-are-the-different-types-of-drivers-available-in-webdriver](https://www.lambdatest.com/software-testing-questions/what-are-the-different-types-of-drivers-available-in-webdriver)
 
| **Driver Name** | **Browser Target** | **Purpose / Role** | **When to Use** |
|---|---|---|---|
| **ChromeDriver** | Google Chrome | Automates Google Chrome browser using WebDriver protocol | Use for automating official Google Chrome |
| **ChromiumDriver** | Chromium (open-source) | Automates Chromium browser (open-source base of Chrome) | Use for raw Chromium builds or Chromium-based browsers |
| **GeckoDriver** | Mozilla Firefox | Acts as a bridge for automating Firefox with Selenium | Use for Firefox automation (versions 48+). It supports W3C Protocall |
| **Firefox Driver** | Mozilla Firefox | The Selenium interface for Firefox that internally uses GeckoDriver | Informal term; GeckoDriver is the actual executable used |
 
**Key takeaway:**
 
- For **Chrome**, use **ChromeDriver** (unless you specifically want Chromium, then use **ChromiumDriver**).
- For **Firefox**, use **GeckoDriver** (the actual binary) which Selenium uses via its Firefox Driver interface.
 
**What is HtmlUnitDriver?**
 
**HtmlUnitDriver** is a **headless browser driver** for **Selenium WebDriver** that uses the **HtmlUnit** browser under the hood.
 
**Headless Browsers Overview**
 
| **Feature** | **HtmlUnitDriver** | **Headless Chrome** | **Headless Firefox** |
|---|---|---|---|
| **Engine** | Simulated (HtmlUnit) | Blink (same as Chrome) | Gecko (same as Firefox) |
| **Rendering** | ❌ No real rendering | ✅ Full real browser rendering | ✅ Full real browser rendering |
| **JavaScript Support** | ⚠️ Limited / Unreliable | ✅ Full modern JS support | ✅ Full modern JS support |
| **Headless by default** | ✅ Yes | ❌ No (needs to be set via options) | ❌ No (needs to be set via options) |
| **Performance** | 🚀 Fast (no GUI, no rendering) | ⚡ Fast, but heavier than HtmlUnit | ⚡ Fast, but heavier than HtmlUnit |
| **Realistic behavior** | ❌ No | ✅ Yes | ✅ Yes |
| **Cross-language support** | ❌ Java only | ✅ All Selenium languages | ✅ All Selenium languages |
| **Best used for** | Lightweight tests (Java) | Real browser testing, scraping | Real browser testing, scraping |
| **JavaScript-heavy sites** | ❌ Not reliable | ✅ Fully supported | ✅ Fully supported |
 
### Selenium Locators
 
[https://www.selenium.dev/documentation/webdriver/elements/locators/#xpath](https://www.selenium.dev/documentation/webdriver/elements/locators/#xpath)
 
|  |  |
|---|---|
| class name | Locates elements whose class name contains the search value (compound class names are not permitted) |
| css selector | Locates elements matching a CSS selector |
| id | Locates elements whose ID attribute matches the search value |
| name | Locates elements whose NAME attribute matches the search value |
| link text (only for links) | Locates anchor elements whose visible text matches the search value |
| partial link text (only for links) | Locates anchor elements whose visible text contains the search value. If multiple elements are matching, only the first one will be selected. |
| tag name | Locates elements whose tag name matches the search value |
| xpath | Locates elements matching an XPath expression |
 
### CSS Selector
 
- [https://www.geeksforgeeks.org/software-testing/selenium-css-selectors/](https://www.geeksforgeeks.org/software-testing/selenium-css-selectors/)
- Also read my note
 
### Xpath
 
[https://bugbug.io/blog/testing-frameworks/the-ultimate-xpath-cheat-sheet/](https://bugbug.io/blog/testing-frameworks/the-ultimate-xpath-cheat-sheet/)
 
**Basic XPath Syntax:**
 
- / - Selects from the root node.
- // - Selects nodes anywhere in the document.
- . - Represents the current node.
- .. - Represents the parent of the current node.
 
**Selectors:**
 
- element - Selects all elements with the given name.
- @attribute - Selects the value of the specified attribute.
- * - Selects all child elements.
- text() - Selects the text within an element.
- [predicate\] - Adds a condition to filter nodes.
 
**Predicates:**
 
- [name='value'\] - Selects nodes with the specified attribute value.
- [position()\] - Selects nodes based on their position.
- [last()\] - Selects the last node of a given type.
- [contains(@attribute, 'value')\] - Selects nodes with attribute values containing 'value'.
- [not(predicate)\] - Negates a condition.
 
**Axes:**
 
- ancestor:: - Selects all ancestors.
- ancestor-or-self:: - Selects ancestors and the current node.
- child:: - Selects all children.
- descendant:: - Selects all descendants.
- descendant-or-self:: - Selects descendants and the current node.
- following:: - Selects all following nodes.
- following-sibling:: - Selects following siblings.
- parent:: - Selects the parent node.
- preceding:: - Selects all preceding nodes.
- preceding-sibling::- Selects preceding siblings.
- self:: - Selects the current node.
 
**Operators:**
 
- = - Equal to.
- != - Not equal to.
- < - Less than.
- <= - Less than or equal to.
- > - Greater than.
- >= - Greater than or equal to.
- and - Logical AND.
- or - Logical OR.
- not - Logical NOT.
 
**Functions (Examples):**
 
- name() - Returns the name of the current node.
- count(nodes) - Returns the number of nodes in the node-set.
- concat(string1, string2) - Concatenates two strings.
- substring(string, start, length) - Returns a substring.
- contains(string, substr) - Checks if a string contains a substring.
- normalize-space(string) - Removes leading/trailing whitespace and collapses spaces.
 
**Examples:**
 
- /bookstore/book - Selects all book elements in the root bookstore.
- //title\[text()='XPath'\] - Selects title elements with text 'XPath' anywhere in the document.
- //\*\[@id='myId'\] - Selects elements with the attribute id equal to 'myId'.
- /bookstore/book\[position()=1\] - Selects the first book element.
- //div\[@class='highlight'\]//p - Selects p elements within div with class 'highlight'.
- //a\[contains(@href, 'example.com')\] - Selects a elements with 'example.com' in the href attribute.
 
### Web Element commands
 
[https://toolsqa.com/selenium-webdriver/webelement-commands/](https://toolsqa.com/selenium-webdriver/webelement-commands/)
 
### Automating non-HTML objects (Flash, video players, etc.)
 
Quick tutorial: [https://www.guru99.com/flash-testing-selenium.html](https://www.guru99.com/flash-testing-selenium.html)
 
[https://learn-automation.com/flash-testing-with-selenium-webdriver/](https://learn-automation.com/flash-testing-with-selenium-webdriver/)
 
### Window Operations
 
[https://www.selenium.dev/documentation/webdriver/interactions/windows/](https://www.selenium.dev/documentation/webdriver/interactions/windows/)
 
### Frames
 
[https://www.geeksforgeeks.org/software-testing/how-to-handle-iframe-in-selenium-with-java/](https://www.geeksforgeeks.org/software-testing/how-to-handle-iframe-in-selenium-with-java/)
 
### Alerts
 
[https://www.geeksforgeeks.org/software-testing/how-to-handle-alert-in-selenium-using-java/](https://www.geeksforgeeks.org/software-testing/how-to-handle-alert-in-selenium-using-java/)
 
### Dropdowns
 
[https://toolsqa.com/selenium-webdriver/dropdown-in-selenium/](https://toolsqa.com/selenium-webdriver/dropdown-in-selenium/)
 
Handling non-select dropdowns (custom dropdowns using divs/spans):
 
Dropdown options need to be identified as a normal web element, instead of Select class.
 
### Checkboxes and Radio Buttons
 
[https://toolsqa.com/selenium-webdriver/selenium-checkbox/](https://toolsqa.com/selenium-webdriver/selenium-checkbox/)
 
[https://toolsqa.com/selenium-webdriver/selenium-radio-buttons/](https://toolsqa.com/selenium-webdriver/selenium-radio-buttons/)
 
### Selenium Exceptions
 
[https://www.geeksforgeeks.org/software-testing/exceptions-selenium-java/](https://www.geeksforgeeks.org/software-testing/exceptions-selenium-java/)
 
[https://testgrid.io/blog/how-to-handle-common-exceptions-in-selenium/](https://testgrid.io/blog/how-to-handle-common-exceptions-in-selenium/)
 
### Wait handling
 
- Read my notes
- [https://testgrid.io/blog/waits-in-selenium/](https://testgrid.io/blog/waits-in-selenium/)
 
### Actions
 
- Read my notes
- [https://www.selenium.dev/selenium/docs/api/java/org/openqa/selenium/interactions/Actions.html](https://www.selenium.dev/selenium/docs/api/java/org/openqa/selenium/interactions/Actions.html)
 
### Java script Executor
 
- Read my notes
- [https://www.geeksforgeeks.org/java/javascriptexecutor-in-selenium/](https://www.geeksforgeeks.org/java/javascriptexecutor-in-selenium/)
- Scrolling in Headless browser:
  - Re check this - [https://stackoverflow.com/questions/69596547/how-to-scroll-in-selenium-headless-mode-using-java](https://stackoverflow.com/questions/69596547/how-to-scroll-in-selenium-headless-mode-using-java)
- Javascript exception:
 
#### AI Answer:
 
- In Selenium WebDriver, a JavascriptException is raised when an error occurs during the execution of JavaScript code supplied by the user. This typically happens when using the executeScript() method to inject and run JavaScript directly within the browser context.
- **Common Causes of JavascriptException:**
  - Syntactical Errors in JavaScript
  - Referencing Undefined or Null Objects
  - Incorrect Element References
- **Handling JavascriptException:**
  - Thorough JavaScript Validation:
  - Error Handling within JavaScript:
  - Implement try-catch blocks within the JavaScript code
- Difference between executeScript and executeAsyncScript
 
#### AI Answer:
 
- The key difference between executeScript and executeAsyncScript in Selenium's JavascriptExecutor lies in how they handle script execution and WebDriver's waiting behavior.
- **1. Synchronous vs. Asynchronous Execution:**
- executeScript(): This method executes JavaScript code synchronously. WebDriver will wait until the script has fully completed its execution and returns a result (if any) before proceeding to the next Selenium command. This is suitable for simple, immediate actions like modifying element properties, triggering events, or performing calculations that don't involve waiting for external resources.
- Java
 
  ```java
      JavascriptExecutor js = (JavascriptExecutor) driver;
      js.executeScript("document.getElementById('myElement').style.backgroundColor = 'red';");
      // WebDriver will wait for the background color to be set before moving on.
  ```
 
- executeAsyncScript(): This method executes JavaScript code asynchronously. WebDriver does not wait for the script to complete on its own. Instead, it injects a callback function as the last argument to the JavaScript code. WebDriver will only proceed to the next command after this callback function is explicitly invoked within the executed JavaScript. This is essential for handling asynchronous operations like AJAX calls, setTimeout, or other background processes where the result isn't available immediately.
- Java
 
  ```java
      JavascriptExecutor js = (JavascriptExecutor) driver;
      js.executeAsyncScript(
          "var callback = arguments[arguments.length - 1];" +
          "setTimeout(function() { callback('Script completed asynchronously'); }, 3000);"
      );
      // WebDriver will wait for the 'callback' function to be invoked after 3 seconds.
  ```
 
- **2. Callback Mechanism:**
- executeScript():
- No callback mechanism is involved. The script executes and returns its value directly.
- executeAsyncScript():
- Requires the executed JavaScript to explicitly call a provided callback function (passed as the last argument) to signal completion and potentially pass back a result to WebDriver.
- **3. Use Cases:**
- executeScript():
- Ideal for direct manipulation of the DOM, triggering events, retrieving immediate values, or any JavaScript that completes quickly and doesn't rely on future events.
- executeAsyncScript():
- Necessary for interacting with asynchronous client-side operations, such as waiting for AJAX requests to complete, implementing custom waits based on browser-side events, or handling setTimeout and setInterval functions within the browser context.
 
### Chrom Options
 
- [https://www.geeksforgeeks.org/software-testing/how-do-i-pass-options-to-the-selenium-chrome-driver-using-java/](https://www.geeksforgeeks.org/software-testing/how-do-i-pass-options-to-the-selenium-chrome-driver-using-java/)
- [https://www.selenium.dev/documentation/webdriver/drivers/options/](https://www.selenium.dev/documentation/webdriver/drivers/options/)
- [https://japneetsachdeva.medium.com/browseroptions-breakdown-for-sdets-using-selenium-webdriver-f9c90fe4f278](https://japneetsachdeva.medium.com/browseroptions-breakdown-for-sdets-using-selenium-webdriver-f9c90fe4f278)
 
<mark><u>**Other related topics**</u></mark>
 
#### • Using addArguments() vs setArguments() in ChromeOptions.
 
From ChatGPT:\
**🧩 1. addArguments()**
 
**Purpose:**\
Adds one or more **command-line arguments** to the existing list of arguments for Chrome.
 
**Behavior:**
 
- Appends arguments — it does **not replace** existing ones.
- Can be called multiple times to add more flags.
 
**Example:**
 
```java
ChromeOptions options = new ChromeOptions();
options.addArguments("--headless");           // adds headless mode
options.addArguments("--disable-gpu");        // adds another argument
options.addArguments("--window-size=1920,1080");
```
 
After these calls, Chrome will be launched with all three flags.
 
✅ **Use when:** You want to keep previously added arguments and just add new ones.
 
---
 
**🧩 2. setArguments()**
 
**Purpose:**\
**Replaces** the entire argument list with the one you provide.
 
**Behavior:**
 
- Clears any previously set arguments and replaces them with the provided list.
- Typically used when you already have a complete list of arguments and don’t want to append.
 
**Example:**
 
```java
ChromeOptions options = new ChromeOptions();
options.addArguments("--headless");  // Adds headless
 
// Now we replace all existing arguments:
options.setArguments(Arrays.asList("--incognito", "--start-maximized"));
```
 
After this, only --incognito and --start-maximized will be used — the earlier --headless is **removed**.
 
✅ **Use when:** You want to define a fresh, complete set of arguments from scratch.
 
#### • Disabling extensions or enabling incognito mode in Chrome.
 
Disable:
 
```java
	ChromeOptions options = new ChromeOptions();
options.addArguments("--disable-extensions"); // disables all Chrome extensions
WebDriver driver = new ChromeDriver(options);
```
 
Enable:
 
```java
ChromeOptions options = new ChromeOptions();
// Load a local extension (.crx file)
options.addExtensions(new File("path/to/extension.crx"));
WebDriver driver = new ChromeDriver(options);
```
 
#### • Headless browser testing using Selenium.
 
[https://toolsqa.com/selenium-webdriver/selenium-headless-browser-testing/](https://toolsqa.com/selenium-webdriver/selenium-headless-browser-testing/)
 
#### • Setting up proxies via ChromeOptions.
 
[https://www.zenrows.com/blog/selenium-proxy-java#0mplement-rotating-proxy](https://www.zenrows.com/blog/selenium-proxy-java%230mplement-rotating-proxy)
 
- DesiredCapabilities vs ChromeOptions (in older Selenium versions).
 
- [https://www.browserstack.com/guide/desired-capabilities-in-selenium-webdriver](https://www.browserstack.com/guide/desired-capabilities-in-selenium-webdriver)
- [https://www.lambdatest.com/blog/desired-capabilities-in-selenium-testing/](https://www.lambdatest.com/blog/desired-capabilities-in-selenium-testing/)
 
##### From ChatGPT:
 
**🧩 1. What They Are**
 
| **Term** | **Description** |
|---|---|
| **DesiredCapabilities** | A generic container that stores key–value pairs of desired browser configuration (legacy concept from Selenium 2 & 3). |
| **ChromeOptions** | A class specifically designed to configure **Google Chrome** (browser-specific options like headless mode, extensions, arguments, etc.). |
 
---
 
**🧠 2. The Evolution**
 
**🕹 Selenium 3 (and older):**
 
- DesiredCapabilities was commonly used to set browser preferences.
- ChromeOptions existed, but you often had to *merge* it into DesiredCapabilities.
 
Example:
 
```java
DesiredCapabilities caps = new DesiredCapabilities();
ChromeOptions options = new ChromeOptions();
options.addArguments("--headless");
 
caps.setCapability(ChromeOptions.CAPABILITY, options);
 
WebDriver driver = new ChromeDriver(caps);
```
 
👉 Here, both were used together.
 
---
 
**⚙️ Selenium 4 (current versions):**
 
- **DesiredCapabilities is deprecated** for most direct browser use.
- Browser-specific option classes like ChromeOptions, FirefoxOptions, EdgeOptions, etc., **replace** it.
- They already inherit from the capabilities interface internally.
 
Now you just do:
 
```java
ChromeOptions options = new ChromeOptions();
options.addArguments("--headless");
options.addArguments("--disable-extensions");
 
WebDriver driver = new ChromeDriver(options);
```
 
No need for DesiredCapabilities anymore.
 
---
 
**🧩 3. When You Still See DesiredCapabilities**
 
| **Use Case** | **Why It’s Used** |
|---|---|
| **RemoteWebDriver / Selenium Grid** | To define capabilities (browser name, version, platform) when connecting to a remote node. |
| **Cloud Testing Platforms** (BrowserStack, LambdaTest, etc.) | They often still expect JSON-style “capabilities,” where DesiredCapabilities or a merged Options object is serialized and sent. |
 
Example for remote setup:
 
```java
ChromeOptions options = new ChromeOptions();
options.addArguments("--headless");
 
DesiredCapabilities caps = new DesiredCapabilities();
caps.setCapability("browserName", "chrome");
caps.setCapability("platformName", "Windows 11");
caps.merge(options);
 
WebDriver driver = new RemoteWebDriver(new URL("http://localhost:4444/"), caps);
```
 
---
 
**🧩 4. Summary Table**
 
| **Feature** | **DesiredCapabilities** | **ChromeOptions** |
|---|---|---|
| **Purpose** | Generic container for desired browser properties | Chrome-specific configuration (arguments, extensions, prefs) |
| **Selenium 3** | Commonly used | Often merged with it |
| **Selenium 4+** | Largely deprecated for local drivers | Recommended, modern approach |
| **Scope** | Any browser | Chrome only |
| **Preferred in 2025** | ❌ No | ✅ Yes |
 
---
 
✅ **In short:**
 
In Selenium 4 and later, **use ChromeOptions instead of DesiredCapabilities** when configuring Chrome.\
Only use DesiredCapabilities when you need to pass generic metadata for **remote or cloud executions**.
 
#### • Launching browsers with custom profiles.
 
- [https://www.browserstack.com/docs/automate/selenium/firefox-profile#Selenium_4_W3C](https://www.browserstack.com/docs/automate/selenium/firefox-profile#Selenium_4_W3C)
- [https://toolsqa.com/selenium-webdriver/custom-firefox-profile/](https://toolsqa.com/selenium-webdriver/custom-firefox-profile/)
 
#### Options vs  DesiredCapabilities vs Profiles
 
**🧠 Overview**
 
| **Concept** | **What it controls** | **Typical usage** | **Selenium 4 status** |
|---|---|---|---|
| **Options** | Browser **startup configuration** (arguments, extensions, headless mode, binary path) | Browser-specific tuning (ChromeOptions, FirefoxOptions, etc.) | ✅ Modern & preferred |
| **DesiredCapabilities** | **Generic “wish list”** for browser and environment (browser name, version, platform) | Selenium Grid / RemoteWebDriver / Cloud testing | ⚠️ Largely deprecated for local use |
| **Profiles** | **User environment** inside the browser (bookmarks, cookies, preferences, saved logins) | Firefox or Chrome user profiles | ✅ Still supported, optional |
 
---
 
**🧩 1. Options (Modern Browser Configurations)**
 
Each browser has its own Options class:
 
- ChromeOptions
- FirefoxOptions
- EdgeOptions
- SafariOptions
 
These classes define how the **browser starts up**.
 
**Example — ChromeOptions:**
 
```java
ChromeOptions options = new ChromeOptions();
options.addArguments("--headless");
options.addArguments("--disable-extensions");
options.addArguments("--window-size=1920,1080");
WebDriver driver = new ChromeDriver(options);
```
 
🔹 **Used for:** command-line arguments, headless mode, binary path, extensions, preferences, debugging ports, etc.\
🔹 **Selenium 4 note:** Options internally extend MutableCapabilities, so you rarely need DesiredCapabilities anymore.
 
---
 
**🧩 2. DesiredCapabilities (Legacy / Grid Use)**
 
This is an older, **generic** way to describe what kind of browser environment you “desire.”
 
Example:
 
```java
DesiredCapabilities caps = new DesiredCapabilities();
caps.setBrowserName("chrome");
caps.setPlatform(Platform.WINDOWS);
caps.setVersion("latest");
```
 
In Selenium 3, you’d often merge Options into DesiredCapabilities:
 
```java
ChromeOptions options = new ChromeOptions();
options.addArguments("--headless");
 
caps.merge(options);
```
 
In Selenium 4+, you usually skip DesiredCapabilities for local runs, but it’s **still useful for remote testing** (Selenium Grid, BrowserStack, LambdaTest, etc.) where you describe environment metadata.
 
---
 
**👤 3. Profiles (Browser User Data)**
 
A **profile** represents a browser’s **user data directory** — bookmarks, cookies, extensions, saved sessions, and preferences.
 
**🔹 Firefox Example:**
 
```java
FirefoxProfile profile = new FirefoxProfile();
profile.setPreference("intl.accept_languages", "en-US, en");
profile.setPreference("dom.webnotifications.enabled", false);
 
FirefoxOptions options = new FirefoxOptions();
options.setProfile(profile);
 
WebDriver driver = new FirefoxDriver(options);
```
 
**🔹 Chrome Example:**
 
For Chrome, you load an existing user profile:
 
```java
ChromeOptions options = new ChromeOptions();
options.addArguments("user-data-dir=C:/Users/You/AppData/Local/Google/Chrome/User Data");
options.addArguments("profile-directory=Default");
 
WebDriver driver = new ChromeDriver(options);
```
 
🔹 **Used for:** maintaining login sessions, disabling notifications, using custom cookies, etc.
 
---
 
**🧩 Summary Table**
 
| **Feature** | **Options** | **DesiredCapabilities** | **Profile** |
|---|---|---|---|
| **Purpose** | Configure browser startup | Define desired environment | Customize user data/session |
| **Browser-specific?** | Yes (ChromeOptions, FirefoxOptions, etc.) | No (generic) | Yes (FirefoxProfile, Chrome user profile) |
| **Modern Selenium use** | ✅ Recommended | ⚠️ Only for remote/cloud runs | ✅ Optional |
| **Example usage** | --headless, --disable-extensions | browserName=chrome, platformName=Windows | Saved cookies, bookmarks |
| **Layer** | Browser configuration | Session setup metadata | User environment |
 
---
 
**🧩 Relationship Diagram**
 
```
┌────────────────────────────────────┐
│ Selenium WebDriver Session         │
│  ├── DesiredCapabilities (What you want)   │
│  ├── Options (How to start browser)        │
│  └── Profile (Who you are / saved data)    │
└────────────────────────────────────┘
```
 
---
 
✅ **In short:**
 
- Use **Options** to control how the browser launches.
- Use **DesiredCapabilities** for remote environments or grid setups.
- Use **Profiles** to load or simulate a user’s browser environment.
 
#### • Handling browser pop-ups, alerts, and downloads.
 
Already added above
 
#### • Disable plugins and extensions in other browsers
 
##### From ChatGPT:
 
**🧩 1. Google Chrome**
 
Use ChromeOptions (like you already know):
 
```java
ChromeOptions options = new ChromeOptions();
options.addArguments("--disable-extensions");
options.addArguments("--disable-plugins");
WebDriver driver = new ChromeDriver(options);
```
 
🔹 --disable-extensions → turns off all Chrome extensions\
🔹 --disable-plugins → disables old NPAPI-style plugins (mostly deprecated now)\
🔹 This works for **Selenium 4.x** and **ChromeDriver**.
 
---
 
**🦊 2. Mozilla Firefox**
 
Use FirefoxOptions + (optionally) FirefoxProfile.
 
Unlike Chrome, Firefox doesn’t have a --disable-extensions flag,\
but you can **start with a clean temporary profile** or disable specific extension features via preferences.
 
**Option 1: Use a temporary profile (no extensions at all)**
 
```java
FirefoxOptions options = new FirefoxOptions();
options.setProfile(new FirefoxProfile());  // fresh profile with no extensions
WebDriver driver = new FirefoxDriver(options);
```
 
**Option 2: Disable specific plugin features (legacy):**
 
```java
FirefoxProfile profile = new FirefoxProfile();
profile.setPreference("plugin.state.flash", 0);  // disable Flash plugin
profile.setPreference("extensions.enabledScopes", 0);  // disable all extensions
profile.setPreference("extensions.autoDisableScopes", 15);
 
FirefoxOptions options = new FirefoxOptions();
options.setProfile(profile);
WebDriver driver = new FirefoxDriver(options);
```
 
🔹 extensions.enabledScopes = 0 tells Firefox not to load extensions from any scope (user/system).
 
---
 
**🪟 3. Microsoft Edge (Chromium-based)**
 
Edge uses the same engine as Chrome now, so you can use similar arguments:
 
```java
EdgeOptions options = new EdgeOptions();
options.addArguments("--disable-extensions");
options.addArguments("--disable-plugins");
WebDriver driver = new EdgeDriver(options);
```
 
🔹 Works exactly like Chrome’s arguments since Edge uses the Chromium engine.
 
---
 
**🍎 4. Safari**
 
Safari has very limited configurability — Apple’s WebDriver does **not** expose APIs to disable or enable extensions dynamically.\
However, you can:
 
- Disable extensions manually in Safari preferences before running tests.
- Safari WebDriver runs in a **clean automation mode**, so extensions are typically **not loaded** anyway.
 
✅ So by default, **SafariDriver runs without extensions**.
 
---
 
**🧠 Summary Table**
 
| **Browser** | **Method / Class** | **Disable Extensions / Plugins** |
|---|---|---|
| **Chrome** | ChromeOptions | --disable-extensions / --disable-plugins |
| **Firefox** | FirefoxOptions + FirefoxProfile | extensions.enabledScopes=0, extensions.autoDisableScopes=15 |
| **Edge (Chromium)** | EdgeOptions | --disable-extensions, --disable-plugins |
| **Safari** | SafariOptions | Not configurable (extensions not loaded in automation mode) |
 
---
 
✅ **In short:**
 
- **Chromium browsers** (Chrome, Edge, Brave, Opera): use --disable-extensions.
- **Firefox**: start with a clean profile or disable scopes via preferences.
- **Safari**: runs clean by default — no extensions in automation mode.
 
### Screenshot Capture
 
Selenium 3: Read my notes
 
Selenium 4: <img width="975" height="109" alt="image" src="https://github.com/user-attachments/assets/b78c0c8f-a7c7-4caa-a0a1-1885676e87b2" />

 
### Listeners
 
Refer this for TestNG Itestistener - [https://toolsqa.com/testng/testng-listeners/](https://toolsqa.com/testng/testng-listeners/)
 
Refer my notes for Webdriver Eventfiring Listener
 
### Extent Report
 
[https://www.lambdatest.com/blog/extent-reports-in-selenium/](https://www.lambdatest.com/blog/extent-reports-in-selenium/)
 
### Actions
 
- Read my notes
- [https://www.geeksforgeeks.org/software-testing/how-to-handle-action-class-in-selenium/](https://www.geeksforgeeks.org/software-testing/how-to-handle-action-class-in-selenium/)
 
#### Other Related topics:
 
#### • Differences between JavaScript event triggers and Selenium native actions.
 
[https://www.geeksforgeeks.org/software-testing/difference-between-webdriver-click-and-javascript-click/](https://www.geeksforgeeks.org/software-testing/difference-between-webdriver-click-and-javascript-click/)
 
#### • Handling dynamic menus and tooltips.
 
[https://toolsqa.com/selenium-webdriver/tooltip-in-selenium/](https://toolsqa.com/selenium-webdriver/tooltip-in-selenium/)
 
#### • Chaining actions with build() and perform().
 
Example:
 
```java
	        Actions actions = new Actions(driver);
        	// Chain actions and execute
     	   actions.moveToElement(elementToHover)
               .click(elementToClick)
               .build()
               .perform();
```
 
#### • Differences between click(), click(element), doubleClick(), and contextClick().
 
- **Target:**
 
click() targets the current mouse location, while click(WebElement target) targets a specific WebElement.
 
- **Arguments:**
 
click() takes no arguments, while click(WebElement target) requires a WebElement as an argument.
 
- **Convenience:**
 
click(WebElement target) is often more convenient when you want to click a known element, as it handles the mouse movement to the element's center for you. click() is useful when you need more precise control over the click location or when dealing with scenarios where the mouse is already in the correct position.
 
#### • Sending keys to elements and keyboard shortcuts.
 
- Read my notes
- [https://toolsqa.com/selenium-webdriver/keyboard-events-in-selenium/](https://toolsqa.com/selenium-webdriver/keyboard-events-in-selenium/)
 
#### Others
 
- Mouse hover and text selection techniques.
 
- Handling complex UI interactions via Selenium.
 
- Waiting for elements to be visible after hover.
 
- Using JavaScript executor to manipulate DOM or events.
 
### Selenium Grid
 
- Read my notes
- <Prepare with Selenium 4 later\>
- stopping Selenium Grid Hub and Nodes
  - [https://stackoverflow.com/questions/2514803/how-to-close-selenium-hub-grid-from-command-prompt](https://stackoverflow.com/questions/2514803/how-to-close-selenium-hub-grid-from-command-prompt)
    - This link is outdated, read it just for reference
 
### Excel in Selenium
 
- Read my notes
  - Or
- [https://toolsqa.com/selenium-webdriver/excel-in-selenium/](https://toolsqa.com/selenium-webdriver/excel-in-selenium/)
 
### TestNG
 
- Read my notes
- [https://www.toolsqa.com/testng/what-is-testng/](https://www.toolsqa.com/testng/what-is-testng/)
 
### Selenium Miscellaneous
 
#### getCssValue()
 
Exmaple:
 
```java
// Locate a web element (e.g., a button)
        WebElement button = driver.findElement(By.id("myButton"));
 
        // Get the value of a CSS property (e.g., background-color)
        String backgroundColor = button.getCssValue("background-color");
        System.out.println("Background color of the button: " + backgroundColor);
 
        // Get the value of another CSS property (e.g., font-size)
        String fontSize = button.getCssValue("font-size");
        System.out.println("Font size of the button: " + fontSize);
```
 
#### Business Process Testing
 
##### AI Answer:
 
Business Process Testing (BPT) in the context of Selenium involves automating the validation of end-to-end business workflows within a web application. While Selenium itself is a tool for automating web browser interactions, BPT focuses on structuring these automations to reflect real-world user journeys and business scenarios.
 
**Here's how BPT is applied with Selenium:**
 
- **Identify Business Processes**
 
such as "Customer Order Placement," "User Registration," or "Product Search and Purchase."
 
- **Break Down into Components**
 
(e.g., "Login," "Add Item to Cart," "Checkout").
 
- **Develop Selenium Scripts for Components**
 
#### Challenges in IE browser
 
- [https://toolsqa.com/selenium-webdriver/challenges-to-run-selenium-scripts-with-ie-browser/](https://toolsqa.com/selenium-webdriver/challenges-to-run-selenium-scripts-with-ie-browser/)
- **AI Answer:** Although Selenium officially no longer supports standalone Internet Explorer as of June 2022, the IE driver can still be used for Microsoft Edge in IE Compatibility Mode.
 
#### Differences and use cases of Selenium WebDriver, RC, IDE, and Grid
 
- [https://www.geeksforgeeks.org/software-testing/selenium-webdriver-vs-rc-vs-ide/](https://www.geeksforgeeks.org/software-testing/selenium-webdriver-vs-rc-vs-ide/)
 
