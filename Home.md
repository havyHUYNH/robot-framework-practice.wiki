Welcome to the robot-framework-practice wiki!
<html>
<body>
<!--StartFragment--><html><head></head><body><p>Below is the <strong>technical English version</strong>, structured for repository Wiki documentation and intended for senior engineers and automation architects.</p><hr><h1>Robot Framework Architecture – Technical Overview</h1><h2>1. Library Architecture Overview</h2><p>Robot Framework (RF) is a <strong>keyword-driven test automation framework</strong>.<br>It does not directly control browsers, databases, or operating systems. Instead, it operates as a <strong>high-level orchestration engine</strong> that delegates execution to underlying libraries.</p><hr><h2>1.1 Architectural Hierarchy</h2><pre><code>Test Script (.robot)
        ↓
Application Keyword File (.robot)
        ↓
Libraries (Built-in / External)
</code></pre><hr><h2>1.2 Test Script Layer (.robot)</h2><p><strong>Purpose:</strong> Business orchestration layer</p><p>Characteristics:</p><ul><li><p>Defines test cases</p></li><li><p>Expresses business behavior</p></li><li><p>Invokes high-level keywords</p></li><li><p>Should not contain locators or technical implementation details</p></li></ul><p>Example:</p><pre><code class="language-robot">*** Test Cases ***
User Login With Valid Credentials
    Login With Valid Credentials
    Verify Dashboard Is Visible
</code></pre><p>This layer focuses exclusively on <strong>behavior definition</strong>, not implementation.</p><hr><h2>1.3 Application Keyword File (.robot Resource)</h2><p><strong>Purpose:</strong> Abstraction and reuse layer</p><p>Characteristics:</p><ul><li><p>Contains reusable custom keywords</p></li><li><p>Encapsulates technical steps</p></li><li><p>Aggregates low-level operations into business-level actions</p></li><li><p>Reduces coupling between test cases and automation libraries</p></li></ul><p>Example:</p><pre><code class="language-robot">*** Keywords ***
Login With Valid Credentials
    Open Login Page
    Input Username    ${VALID_USER}
    Input Password    ${VALID_PASSWORD}
    Click Login Button
</code></pre><p>This layer acts as a <strong>behavior abstraction boundary</strong>.</p><hr><h2>1.4 Libraries</h2><p>Robot Framework relies on libraries for actual execution logic.</p><h3>1.4.1 Built-in Libraries</h3><p>Included with Robot Framework:</p><ul><li><p>OperatingSystem</p></li><li><p>String</p></li><li><p>Collections</p></li><li><p>DateTime</p></li><li><p>XML</p></li><li><p>Process</p></li></ul><p>These provide utilities for data manipulation and system interaction.</p><hr><h3>1.4.2 External Libraries</h3><p>Installed via pip:</p><ul><li><p>SeleniumLibrary</p></li><li><p>DatabaseLibrary</p></li><li><p>SSHLibrary</p></li><li><p>AppiumLibrary</p></li></ul><p>External libraries provide integration with external systems such as browsers, databases, and remote hosts.</p><hr><h1>2. Script Layered Architecture</h1><p>The execution model can be represented as a layered stack:</p><pre><code>Robot Test Script
        ↓
SeleniumLibrary
        ↓
Selenium WebDriver
        ↓
Browser Driver
        ↓
Browser Runtime
</code></pre><p>Each layer has a clearly defined responsibility.</p><hr><h2>2.1 Layer 1 – Robot Test Script (Behavior Layer)</h2><ul><li><p>Defines business workflows</p></li><li><p>Orchestrates keywords</p></li><li><p>Remains implementation-agnostic</p></li><li><p>Should not depend directly on WebDriver APIs</p></li></ul><p>This is the <strong>orchestration layer</strong>.</p><hr><h2>2.2 Layer 2 – SeleniumLibrary (Adapter Layer)</h2><ul><li><p>Python-based library</p></li><li><p>Maps Robot keywords to Selenium WebDriver calls</p></li><li><p>Acts as an adapter between Robot and WebDriver</p></li></ul><p>Example:</p><p>Robot keyword:</p><pre><code>Click Element
</code></pre><p>Translated internally into:</p><pre><code class="language-python">driver.find_element(...).click()
</code></pre><p>This layer abstracts WebDriver complexity.</p><hr><h2>2.3 Layer 3 – Selenium WebDriver (Protocol Layer)</h2><ul><li><p>W3C standardized API</p></li><li><p>Communicates over HTTP</p></li><li><p>Uses JSON-based commands</p></li></ul><p>Example WebDriver request:</p><pre><code>POST /session/{id}/element
</code></pre><p>This layer defines the automation protocol between client and browser driver.</p><hr><h2>2.4 Layer 4 – Browser Driver (Driver Layer)</h2><p>Each browser provides its own driver executable:</p><ul><li><p>Chrome → chromedriver</p></li><li><p>Firefox → geckodriver</p></li><li><p>Edge → msedgedriver</p></li></ul><p>Responsibilities:</p><ul><li><p>Receives HTTP commands from WebDriver</p></li><li><p>Translates commands into native browser instructions</p></li><li><p>Controls browser process lifecycle</p></li></ul><p>This is the <strong>browser-specific integration layer</strong>.</p><hr><h2>2.5 Layer 5 – Browser Runtime (Execution Layer)</h2><ul><li><p>Chrome</p></li><li><p>Firefox</p></li><li><p>Edge</p></li></ul><p>This is where actual DOM interaction and JavaScript execution occur.</p><hr><h1>3. End-to-End Execution Flow</h1><p>Full execution pipeline:</p><pre><code>Test Case (.robot)
    ↓
Custom Keyword (.robot resource)
    ↓
SeleniumLibrary (Python layer)
    ↓
WebDriver API (HTTP + JSON protocol)
    ↓
Browser Driver (Executable)
    ↓
Browser Process
</code></pre><hr><h2>3.1 Responsibility Segmentation</h2>
Layer | Responsibility | Abstraction Level
-- | -- | --
Test Script | Business behavior orchestration | High
App Keywords | Reusable abstraction | Medium
SeleniumLibrary | Adapter to WebDriver | Technical
WebDriver | Standardized protocol | Infrastructure
Browser Driver | Native browser control | System
Browser | Execution runtime | Runtime

<hr><h1>4. Extended Architecture (Page Object + Database Integration)</h1><p>In mature automation frameworks, additional abstraction layers are introduced:</p><pre><code>Test Script
    ↓
Application Keywords
    ↓
Page Objects
    ↓
SeleniumLibrary / DatabaseLibrary
    ↓
WebDrivers
</code></pre><h2>Layer Roles</h2><ul><li><p>Test Script → Business intent definition</p></li><li><p>Application Keywords → Use-case abstraction</p></li><li><p>Page Objects → UI abstraction (locator management)</p></li><li><p>Libraries → Technical adapters</p></li><li><p>Drivers → Browser integration</p></li></ul><p>This structure improves:</p><ul><li><p>Maintainability</p></li><li><p>Scalability</p></li><li><p>Separation of concerns</p></li><li><p>Cross-team collaboration</p></li></ul><hr><h1>5. Core Architectural Principles</h1><ol><li><p>Robot Framework orchestrates keywords only.</p></li><li><p>Libraries implement executable logic.</p></li><li><p>SeleniumLibrary adapts Robot to WebDriver.</p></li><li><p>WebDriver communicates via HTTP/JSON.</p></li><li><p>Browser Driver controls the real browser process.</p></li></ol><hr><h1>6. Design Best Practices</h1><p>For enterprise-grade automation frameworks:</p><ul><li><p>Keep test scripts business-oriented.</p></li><li><p>Encapsulate locators in Page Objects.</p></li><li><p>Avoid exposing low-level Selenium keywords in test cases.</p></li><li><p>Separate UI interaction and database interaction layers.</p></li><li><p>Maintain low coupling and high cohesion.</p></li><li><p>Enforce clear abstraction boundaries.</p></li></ul><hr><h1>7. Summary</h1><p>Robot Framework is:</p><blockquote><p>A high-level keyword-driven orchestration framework built on top of Python libraries and standardized automation protocols.</p></blockquote><p>Its layered architecture ensures:</p><ul><li><p>Clear separation of concerns</p></li><li><p>Protocol standardization (W3C WebDriver)</p></li><li><p>Browser independence</p></li><li><p>Framework extensibility</p></li><li><p>CI/CD compatibility</p></li></ul><hr><p>If needed, this documentation can be extended with:</p><ul><li><p>Clean Architecture mapping</p></li><li><p>Comparison with Playwright / Cypress</p></li><li><p>Enterprise folder structure template</p></li><li><p>CI/CD integration model</p></li></ul></body></html><!--EndFragment-->
</body>
</html>