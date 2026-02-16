<html>
<body>
<!--StartFragment--><html><head></head><body><p>A Robot Framework <code inline="">.robot</code> file is organized into clearly defined sections.<br>Each section has a specific responsibility, enabling separation of concerns and maintainable test architecture.</p><p>Standard structure:</p><pre><code class="language-robot">*** Settings ***
*** Variables ***
*** Test Cases ***
*** Keywords ***
</code></pre><hr><h1>1. Settings Section</h1><p>The <code inline="">*** Settings ***</code> section defines suite-level configuration and dependencies.</p><p>Example:</p><pre><code class="language-robot">*** Settings ***
Documentation     Login test suite
Library           SeleniumLibrary
Resource          ../Resources/AppKeywords.robot
Suite Setup       Open Application
Suite Teardown    Close Application
Test Setup        Prepare Test Data
Test Teardown     Cleanup Test Data
Test Timeout      5s
</code></pre><h2>Key Settings</h2><h3>Documentation</h3><p>Describes the purpose of the test suite.</p><pre><code>Documentation     Some text information about the suite
</code></pre><hr><h3>Library</h3><p>Imports external or built-in libraries.</p><pre><code>Library    SeleniumLibrary
</code></pre><p>Arguments may be provided:</p><pre><code>Library    SeleniumLibrary    timeout=10
</code></pre><hr><h3>Resource</h3><p>Imports reusable <code inline="">.robot</code> files containing custom keywords or variables.</p><pre><code>Resource    ../Resources/CommonKeywords.robot
</code></pre><hr><h3>Suite Setup / Suite Teardown</h3><p>Executed once per test suite.</p><p>Typical use cases:</p><ul><li><p>Open/close browser</p></li><li><p>Initialize environment</p></li></ul><hr><h3>Test Setup / Test Teardown</h3><p>Executed before and after each test case.</p><p>Typical use cases:</p><ul><li><p>Reset test state</p></li><li><p>Prepare or clean up test data</p></li></ul><hr><h3>Test Timeout</h3><p>Defines a maximum execution time for each test case within the suite.</p><pre><code>Test Timeout    5s
</code></pre><p>If exceeded, the test fails.</p><p>Supported units: <code inline="">s</code>, <code inline="">min</code>, <code inline="">h</code></p><hr><h1>2. Variables Section</h1><p>The <code inline="">*** Variables ***</code> section defines reusable data.</p><p>Example:</p><pre><code class="language-robot">*** Variables ***
${BASE_URL}       https://example.com
${BROWSER}        chrome
${TIMEOUT}        10s
@{USERS}          user1    user2
&amp;{CREDENTIALS}    username=user    password=pass
</code></pre><h2>Variable Types</h2>
Type | Syntax | Example
-- | -- | --
Scalar | ${} | ${URL}
List | @{} | @{ITEMS}
Dictionary | &{} | &{DATA}

</body></html><!--EndFragment-->
</body>
</html>