<html>
<body>
<!--StartFragment--><html><head></head><body><h1>1. Basic Project Structure</h1><h2>1.1 Minimal Scalable Layout</h2><pre><code>/ProjectBase
│
├── /Tests
│
├── /Resources
│
└── /Results
</code></pre><h3>Folder Responsibilities</h3>
Directory | Purpose
-- | --
/Tests | Contains all test suites (.robot files)
/Resources | Contains reusable keywords and page objects
/Results | Stores execution logs and reports

<hr><h1>5. Design Principles</h1><h2>5.1 Separation of Concerns</h2><ul><li><p>Test suites define <strong>what</strong></p></li><li><p>App keywords define <strong>how at business level</strong></p></li><li><p>Page objects define <strong>how at UI level</strong></p></li><li><p>Libraries implement <strong>technical execution</strong></p></li></ul><hr><h2>5.2 Naming Conventions</h2><p>Recommended:</p><ul><li><p><code inline="">&lt;Product&gt;.robot</code> → full test suite</p></li><li><p><code inline="">&lt;Product&gt;App.robot</code> → application-level keywords</p></li><li><p><code inline="">&lt;Product&gt;.&lt;Page&gt;.robot</code> → page object</p></li></ul><p>Consistency improves discoverability.</p><hr><h2>5.3 Scalability Considerations</h2><p>For enterprise frameworks:</p><ul><li><p>Avoid flat folder structures</p></li><li><p>Avoid mixing test and resource files</p></li><li><p>Centralize common utilities</p></li><li><p>Enforce product isolation</p></li><li><p>Maintain one responsibility per file</p></li></ul><hr><h1>6. Execution Output</h1><p>All execution artifacts should be stored in:</p><pre><code>/Results
</code></pre><p>Typical outputs:</p><ul><li><p>log.html</p></li><li><p>report.html</p></li><li><p>output.xml</p></li></ul><p>In CI/CD environments, this folder may be overridden via:</p><pre><code>robot --outputdir Results Tests/
</code></pre><hr></body></html><!--EndFragment-->
</body>
</html>