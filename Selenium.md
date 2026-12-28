
# Selenium
## Selenium Webdriver
https://www.lambdatest.com/software-testing-questions/what-are-the-different-types-of-drivers-available-in-webdriver

Driver Name      | Browser Target          | Purpose / Role                                      | When to Use
-----------------|-------------------------|-----------------------------------------------------|-----------------------------------------------
ChromeDriver     | Google Chrome           | Automates Google Chrome using WebDriver protocol.  | Use for automating official Google Chrome.
ChromiumDriver   | Chromium (open-source)  | Automates the open-source Chromium browser.         | Use for raw Chromium builds or Chromium-based browsers.
GeckoDriver      | Mozilla Firefox         | Acts as a bridge between Selenium and Firefox.     | Use for Firefox automation (versions 48+). Supports W3C WebDriver protocol.
Firefox Driver   | Mozilla Firefox         | Selenium interface for Firefox using GeckoDriver. | Informal term; GeckoDriver is the actual executable.

**Key takeaway:**
•	For Chrome, use ChromeDriver (unless you specifically want Chromium, then use ChromiumDriver).
•	For Firefox, use GeckoDriver (the actual binary) which Selenium uses via its Firefox Driver interface.

**What is HtmlUnitDriver?**
HtmlUnitDriver is a headless browser driver for Selenium WebDriver that uses the HtmlUnit browser under the hood.

**Headless Browsers Overview**

Feature                  | HtmlUnitDriver                  | Headless Chrome                       | Headless Firefox
-------------------------|---------------------------------|---------------------------------------|--------------------------------------
Engine                   | Simulated (HtmlUnit)            | Blink (same as Chrome)                | Gecko (same as Firefox)
Rendering                | No real rendering               | Full real browser rendering           | Full real browser rendering
JavaScript Support       | Limited / Unreliable            | Full modern JS support                | Full modern JS support
Headless by default      | Yes                             | No (needs to be set via options)      | No (needs to be set via options)
Performance              | Fast (no GUI, no rendering)     | Fast, but heavier than HtmlUnit       | Fast, but heavier than HtmlUnit
Realistic behavior       | No                              | Yes                                   | Yes
Cross-language support   | Java only                       | All Selenium languages                | All Selenium languages
Best used for            | Lightweight tests (Java)        | Real browser testing, scraping       | Real browser testing, scraping
JavaScript-heavy sites   | Not reliable                    | Fully supported                      | Fully supported

## Selenium Locators
https://www.selenium.dev/documentation/webdriver/elements/locators/#xpath
Locator              | Description
---------------------|--------------------------------------------------------------------------------------------------------------------------------
class name           | Locates elements whose class name contains the search value. Compound class names are not permitted.
css selector         | Locates elements matching a CSS selector.
id                   | Locates elements whose ID attribute matches the search value.
name                 | Locates elements whose NAME attribute matches the search value.
link text            | Locates anchor elements whose visible text exactly matches the search value. (Only for links)
partial link text    | Locates anchor elements whose visible text contains the search value. If multiple elements match, only the first is selected. (Only for links)
tag name             | Locates elements whose tag name matches the search value.
xpath                | Locates elements matching an XPath expression.


## CSS Selector
•	https://www.geeksforgeeks.org/software-testing/selenium-css-selectors/
•	Also read my note
## Xpath
https://bugbug.io/blog/testing-frameworks/the-ultimate-xpath-cheat-sheet/
**Basic XPath Syntax:**
•	/ - Selects from the root node.
•	// - Selects nodes anywhere in the document.
•	. - Represents the current node.
•	.. - Represents the parent of the current node.
**Selectors:**
•	element - Selects all elements with the given name.
•	@attribute - Selects the value of the specified attribute.
•	* - Selects all child elements.
•	text() - Selects the text within an element.
•	[predicate] - Adds a condition to filter nodes.
**Predicates:**
•	[name='value'] - Selects nodes with the specified attribute value.
•	[position()] - Selects nodes based on their position.
•	[last()] - Selects the last node of a given type.
•	[contains(@attribute, 'value')] - Selects nodes with attribute values containing 'value'.
•	[not(predicate)] - Negates a condition.
**Axes:**
•	ancestor:: - Selects all ancestors.
•	ancestor-or-self:: - Selects ancestors and the current node.
•	child:: - Selects all children.
•	descendant:: - Selects all descendants.
•	descendant-or-self:: - Selects descendants and the current node.
•	following:: - Selects all following nodes.
•	following-sibling:: - Selects following siblings.
•	parent:: - Selects the parent node.
•	preceding:: - Selects all preceding nodes.
•	preceding-sibling::- Selects preceding siblings.
•	self:: - Selects the current node.
**Operators:**
•	= - Equal to.
•	!= - Not equal to.
•	< - Less than.
•	<= - Less than or equal to.
•	> - Greater than.
•	>= - Greater than or equal to.
•	and - Logical AND.
•	or - Logical OR.
•	not - Logical NOT.
**Functions (Examples):**
•	name() - Returns the name of the current node.
•	count(nodes) - Returns the number of nodes in the node-set.
•	concat(string1, string2) - Concatenates two strings.
•	substring(string, start, length) - Returns a substring.
•	contains(string, substr) - Checks if a string contains a substring.
•	normalize-space(string) - Removes leading/trailing whitespace and collapses spaces.
**Examples:**
•	/bookstore/book - Selects all book elements in the root bookstore.
•	//title[text()='XPath'] - Selects title elements with text 'XPath' anywhere in the document.
•	//*[@id='myId'] - Selects elements with the attribute id equal to 'myId'.
•	/bookstore/book[position()=1] - Selects the first book element.
•	//div[@class='highlight']//p - Selects p elements within div with class 'highlight'.
•	//a[contains(@href, 'example.com')] - Selects a elements with 'example.com' in the href attribute.

## Web Element commands
https://toolsqa.com/selenium-webdriver/webelement-commands/


## Automating non-HTML objects (Flash, video players, etc.)

Quick tutorial: https://www.guru99.com/flash-testing-selenium.html
		https://learn-automation.com/flash-testing-with-selenium-webdriver/

## Window Operations
https://www.selenium.dev/documentation/webdriver/interactions/windows/

## Frames
https://www.geeksforgeeks.org/software-testing/how-to-handle-iframe-in-selenium-with-java/

## Alerts
https://www.geeksforgeeks.org/software-testing/how-to-handle-alert-in-selenium-using-java/

## Dropdowns
https://toolsqa.com/selenium-webdriver/dropdown-in-selenium/

Handling non-select dropdowns (custom dropdowns using divs/spans):
Dropdown options need to be identified as a normal web element, instead of Select class.
Checkboxes and Radio Buttons
https://toolsqa.com/selenium-webdriver/selenium-checkbox/
https://toolsqa.com/selenium-webdriver/selenium-radio-buttons/

## Selenium Exceptions
https://www.geeksforgeeks.org/software-testing/exceptions-selenium-java/
https://testgrid.io/blog/how-to-handle-common-exceptions-in-selenium/

## Wait handling
•	Read my notes
•	https://testgrid.io/blog/waits-in-selenium/

## Actions
•	Read my notes
•	https://www.selenium.dev/selenium/docs/api/java/org/openqa/selenium/interactions/Actions.html

## Java script Executor
•	Read my notes
•	https://www.geeksforgeeks.org/java/javascriptexecutor-in-selenium/
**•	Scrolling in Headless browser:**
o	Re check this - https://stackoverflow.com/questions/69596547/how-to-scroll-in-selenium-headless-mode-using-java
•	Javascript exception:
**AI Answer:**
	In Selenium WebDriver, a JavascriptException is raised when an error occurs during the execution of JavaScript code supplied by the user. This typically happens when using the executeScript() method to inject and run JavaScript directly within the browser context.
**	Common Causes of JavascriptException:**
•	Syntactical Errors in JavaScript
•	Referencing Undefined or Null Objects
•	Incorrect Element References
**	Handling JavascriptException:**
•	Thorough JavaScript Validation: 
•	Error Handling within JavaScript: 
•	Implement try-catch blocks within the JavaScript code

**•	Difference between executeScript and executeAsyncScript**
AI Answer:
	The key difference between executeScript and executeAsyncScript in Selenium's JavascriptExecutor lies in how they handle script execution and WebDriver's waiting behavior.
	1. Synchronous vs. Asynchronous Execution:
	executeScript(): This method executes JavaScript code synchronously. WebDriver will wait until the script has fully completed its execution and returns a result (if any) before proceeding to the next Selenium command. This is suitable for simple, immediate actions like modifying element properties, triggering events, or performing calculations that don't involve waiting for external resources.
	Java
	    JavascriptExecutor js = (JavascriptExecutor) driver;
    js.executeScript("document.getElementById('myElement').style.backgroundColor = 'red';");
    // WebDriver will wait for the background color to be set before moving on.
	executeAsyncScript(): This method executes JavaScript code asynchronously. WebDriver does not wait for the script to complete on its own. Instead, it injects a callback function as the last argument to the JavaScript code. WebDriver will only proceed to the next command after this callback function is explicitly invoked within the executed JavaScript. This is essential for handling asynchronous operations like AJAX calls, setTimeout, or other background processes where the result isn't available immediately.
	Java
	    JavascriptExecutor js = (JavascriptExecutor) driver;
    js.executeAsyncScript(
        "var callback = arguments[arguments.length - 1];" +
        "setTimeout(function() { callback('Script completed asynchronously'); }, 3000);"
    );
    // WebDriver will wait for the 'callback' function to be invoked after 3 seconds.
	2. Callback Mechanism:
	executeScript(): 
	No callback mechanism is involved. The script executes and returns its value directly.
	executeAsyncScript(): 
	Requires the executed JavaScript to explicitly call a provided callback function (passed as the last argument) to signal completion and potentially pass back a result to WebDriver.
	3. Use Cases:
	executeScript(): 
	Ideal for direct manipulation of the DOM, triggering events, retrieving immediate values, or any JavaScript that completes quickly and doesn't rely on future events.
	executeAsyncScript(): 
	Necessary for interacting with asynchronous client-side operations, such as waiting for AJAX requests to complete, implementing custom waits based on browser-side events, or handling setTimeout and setInterval functions within the browser context.


## Chrom Options
•	https://www.geeksforgeeks.org/software-testing/how-do-i-pass-options-to-the-selenium-chrome-driver-using-java/
•	https://www.selenium.dev/documentation/webdriver/drivers/options/
•	https://japneetsachdeva.medium.com/browseroptions-breakdown-for-sdets-using-selenium-webdriver-f9c90fe4f278
**Other related topics**
• Using addArguments() vs setArguments() in ChromeOptions.
	From ChatGPT:
		🧩 1. addArguments()
**Purpose:**
Adds one or more command-line arguments to the existing list of arguments for Chrome.
**Behavior:**
•	Appends arguments — it does not replace existing ones.
•	Can be called multiple times to add more flags.
**Example:**
ChromeOptions options = new ChromeOptions();
options.addArguments("--headless");           // adds headless mode
options.addArguments("--disable-gpu");        // adds another argument
options.addArguments("--window-size=1920,1080");
After these calls, Chrome will be launched with all three flags.
✅ Use when: You want to keep previously added arguments and just add new ones.
________________________________________
**🧩 2. setArguments()**
Purpose:
Replaces the entire argument list with the one you provide.
Behavior:
•	Clears any previously set arguments and replaces them with the provided list.
•	Typically used when you already have a complete list of arguments and don’t want to append.
Example:
ChromeOptions options = new ChromeOptions();
options.addArguments("--headless");  // Adds headless

// Now we replace all existing arguments:
options.setArguments(Arrays.asList("--incognito", "--start-maximized"));
After this, only --incognito and --start-maximized will be used — the earlier --headless is removed.
✅ Use when: You want to define a fresh, complete set of arguments from scratch.

**• Disabling extensions or enabling incognito mode in Chrome.**
	Disable:
	ChromeOptions options = new ChromeOptions();
options.addArguments("--disable-extensions"); // disables all Chrome extensions
WebDriver driver = new ChromeDriver(options);
Enable:
ChromeOptions options = new ChromeOptions();
// Load a local extension (.crx file)
options.addExtensions(new File("path/to/extension.crx"));
WebDriver driver = new ChromeDriver(options);
• Headless browser testing using Selenium.
	https://toolsqa.com/selenium-webdriver/selenium-headless-browser-testing/
• Setting up proxies via ChromeOptions.
	https://www.zenrows.com/blog/selenium-proxy-java#0mplement-rotating-proxy
• DesiredCapabilities vs ChromeOptions (in older Selenium versions).
•	https://www.browserstack.com/guide/desired-capabilities-in-selenium-webdriver
•	https://www.lambdatest.com/blog/desired-capabilities-in-selenium-testing/

**From ChatGPT:**
What They Are
Term	Description
**DesiredCapabilities**:	A generic container that stores key–value pairs of desired browser configuration (legacy concept from Selenium 2 & 3).
**ChromeOptions**:	A class specifically designed to configure Google Chrome (browser-specific options like headless mode, extensions, arguments, etc.).
________________________________________
🧠 2. The Evolution
🕹 Selenium 3 (and older):
•	DesiredCapabilities was commonly used to set browser preferences.
•	ChromeOptions existed, but you often had to merge it into DesiredCapabilities.
Example:
DesiredCapabilities caps = new DesiredCapabilities();
ChromeOptions options = new ChromeOptions();
options.addArguments("--headless");

caps.setCapability(ChromeOptions.CAPABILITY, options);

WebDriver driver = new ChromeDriver(caps);
👉 Here, both were used together.
________________________________________
⚙️ Selenium 4 (current versions):
•	DesiredCapabilities is deprecated for most direct browser use.
•	Browser-specific option classes like ChromeOptions, FirefoxOptions, EdgeOptions, etc., replace it.
•	They already inherit from the capabilities interface internally.
Now you just do:
ChromeOptions options = new ChromeOptions();
options.addArguments("--headless");
options.addArguments("--disable-extensions");

WebDriver driver = new ChromeDriver(options);
No need for DesiredCapabilities anymore.
________________________________________
🧩 3. When You Still See DesiredCapabilities

Use Case                                      | Why It's Used
---------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------
RemoteWebDriver / Selenium Grid              | To define capabilities (browser name, version, platform) when connecting to a remote node.
Cloud Testing Platforms (BrowserStack,       | They often still expect JSON-style "capabilities", where DesiredCapabilities or a merged Options object is serialized and sent.
LambdaTest, etc.)                            |

Example for remote setup:
ChromeOptions options = new ChromeOptions();
options.addArguments("--headless");

DesiredCapabilities caps = new DesiredCapabilities();
caps.setCapability("browserName", "chrome");
caps.setCapability("platformName", "Windows 11");
caps.merge(options);

WebDriver driver = new RemoteWebDriver(new URL("http://localhost:4444/"), caps);
________________________________________
🧩 4. Summary Table
Feature                  | DesiredCapabilities                                  | ChromeOptions
-------------------------|-----------------------------------------------------|------------------------------------------------
Purpose                  | Generic container for desired browser properties.  | Chrome-specific configuration (arguments, extensions, prefs).
Selenium 3              | Commonly used.                                      | Often merged with it.
Selenium 4+             | Largely deprecated for local drivers.               | Recommended, modern approach.
Scope                    | Supports any browser.                              | Supports Chrome only.
Preferred in 2025        | No                                                  | Yes

________________________________________
✅ In short:
In Selenium 4 and later, use ChromeOptions instead of DesiredCapabilities when configuring Chrome.
Only use DesiredCapabilities when you need to pass generic metadata for remote or cloud executions.



