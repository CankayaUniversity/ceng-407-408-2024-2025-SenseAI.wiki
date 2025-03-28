<html>
<body>
<!--StartFragment--><html><head></head><body><p><strong>SenseAI Test Plan Document</strong></p>
<hr>
<p><strong>1. Introduction</strong></p>
<p><strong>1.1 Project Overview</strong>
SenseAI is a mobile psychology chatbot application designed to offer AI-powered emotional wellness support through multimodal data analysis. The system leverages cutting-edge technologies such as Natural Language Processing (NLP), computer vision (CV), and biometric signals from wearable devices (e.g., smartwatches) to analyze users' emotional states and deliver personalized mental health assistance.</p>
<p><strong>1.2 Purpose of the Test Plan</strong>
The purpose of this document is to define the strategy, objectives, scope, resources, and overall approach to testing for the SenseAI application. It serves as a quality assurance roadmap for validating that all components of the application are functioning as intended, ensuring reliability, security, and performance prior to production release.</p>
<p><strong>1.3 Test Objectives</strong></p>
<ul>
<li>
<p>Validate core input mechanisms including: text-based chat, voice messages, face image uploads, and biometric signals.</p>
</li>
<li>
<p>Verify AI functionality for emotion detection via facial recognition and sentiment analysis.</p>
</li>
<li>
<p>Ensure multimodal data fusion delivers accurate and reliable emotional assessments.</p>
</li>
<li>
<p>Confirm secure and functional user registration, authentication, and session handling.</p>
</li>
<li>
<p>Validate admin functionalities including user management and log auditing.</p>
</li>
<li>
<p>Ensure high usability and visual consistency across light/dark mode and various screen sizes.</p>
</li>
<li>
<p>Identify and mitigate performance bottlenecks under concurrent usage.</p>
</li>
<li>
<p>Assess application resilience under unexpected user behaviors and invalid inputs.</p>
</li>
</ul>
<hr>
<p><strong>2. Test Scope</strong></p>
<p><strong>2.1 In-Scope Features</strong></p>
<ul>
<li>
<p>Email/password and Google OAuth registration and login flows</p>
</li>
<li>
<p>Chatbot engine (AI-driven natural language replies)</p>
</li>
<li>
<p>Biometric input via Google Fit (heart rate, activity levels)</p>
</li>
<li>
<p>Face analysis module using camera or uploaded image</p>
</li>
<li>
<p>Chat history management and sentiment tracking</p>
</li>
<li>
<p>Admin Panel: user blocking, activity logs, analytics dashboard</p>
</li>
<li>
<p>Theme switching (light/dark)</p>
</li>
<li>
<p>API request/response validation</p>
</li>
</ul>
<p><strong>2.2 Out-of-Scope Features</strong></p>
<ul>
<li>
<p>Direct human therapist integration</p>
</li>
<li>
<p>Real-time emotion prediction on live video streams</p>
</li>
<li>
<p>Hardware failures or third-party device SDK bugs</p>
</li>
</ul>
<hr>
<p><strong>3. Test Types</strong></p>

Type | Description
-- | --
Functional Testing | Check if each module behaves as specified (e.g., login, chatbot response, admin features)
UI Testing | Ensure consistent look-and-feel and responsive layout in both themes
AI Validation | Evaluate AI accuracy for emotion recognition from multimodal data
API Testing | Validate RESTful APIs: input, output schema, latency, and error handling
Performance Testing | Assess app performance during high usage (e.g., 100+ concurrent users)
Security Testing | Test session expiry, input sanitization, password protection, and role-based access
Edge Case Testing | Simulate scenarios like empty input, blurry image, multiple faces, long messages, etc.


<html>
<body>
<!--StartFragment--><h3 data-start="168" data-end="195" class=""><strong data-start="172" data-end="195">4. Test Environment</strong></h3>
<ul data-start="197" data-end="562">
<li data-start="197" data-end="257" class="">
<p data-start="199" data-end="257" class=""><strong data-start="199" data-end="211">Frontend</strong>: Flutter-based mobile app targeting Android</p>
</li>
<li data-start="258" data-end="297" class="">
<p data-start="260" data-end="297" class=""><strong data-start="260" data-end="271">Backend</strong>: Node.js and Express.js</p>
</li>
<li data-start="298" data-end="323" class="">
<p data-start="300" data-end="323" class=""><strong data-start="300" data-end="312">Database</strong>: MongoDB</p>
</li>
<li data-start="324" data-end="365" class="">
<p data-start="326" data-end="365" class=""><strong data-start="326" data-end="341">AI Services</strong>: TensorFlow, DeepFace</p>
</li>
<li data-start="366" data-end="437" class="">
<p data-start="368" data-end="437" class=""><strong data-start="368" data-end="386">Authentication</strong>: Firebase Auth (email/password + Google Sign-In)</p>
</li>
<li data-start="438" data-end="484" class="">
<p data-start="440" data-end="484" class=""><strong data-start="440" data-end="454">Biometrics</strong>: Google Fit SDK integration</p>
</li>
<li data-start="485" data-end="562" class="">
<p data-start="487" data-end="562" class=""><strong data-start="487" data-end="496">Tools</strong>: Postman, JMeter, Android Studio Emulator, GitHub Actions (CI/CD)</p>
</li>
</ul>
<html>
<body>

### 5. Roles and Responsibilities

| Role              | Responsibilities                                                                   |
|-------------------|--------------------------------------------------------------------------------------|
| QA Lead           | Author the test strategy, review plans, and supervise test executions               |
| QA Engineer       | Write and run test cases, log and retest bugs, and ensure traceability              |
| Mobile Developer  | Implement feature changes and resolve UI/UX issues                                  |
| Backend Developer | Maintain API functionality and implement fixes from QA feedback                     |
| AI Specialist     | Ensure AI predictions are consistent with real data and improve accuracy if needed  |

---

### 6. Entry and Exit Criteria

**Entry Criteria**
- Feature implementation is complete and deployed to the test environment
- Required API endpoints are functional and documented
- Test database includes test users, images, and sample biometric data

**Exit Criteria**
- All high and medium priority test cases pass
- No critical or blocker-level bugs remain unresolved
- Regression testing is completed for fixed bugs
- Final test summary is approved by project stakeholders

---

### 7. Test Case ID Format

Each test case ID follows this structure:

```
<Module>.<Component>.<Type>.<Index>
```

**Legend**
- `Module`: The main section (e.g., MO = Mobile, API = Backend)
- `Component`: Feature area (e.g., LG = Login, AI = Emotion Detection)
- `Type`: Test type (`fn` = Functional, `ui` = UI, `sec` = Security, etc.)
- `Index`: Sequential number

**Examples**
- `MO.LG.fn.01` → Mobile > Login > Functional Test 01  
- `MO.AI.fn.07` → Mobile > AI > Functional Test 07  
- `MO.SEC.fn.03` → Mobile > Security > Functional Test 03

---

### 8. Risks and Mitigations

| Risk                               | Mitigation Strategy                                     |
|------------------------------------|----------------------------------------------------------|
| Biometric sensors unavailable      | Allow manual mood input as fallback                     |
| Emotion misclassification by AI   | Retrain model with more balanced, real-world datasets   |
| Slow performance on older phones   | Add loading screens and optimize API call latency       |
| Data privacy breaches              | Implement strong encryption and comply with GDPR        |
| Face rotation/multiple faces       | Guide user with UI prompts and reject invalid inputs    |

---

### 9. Deliverables

- ✅ Test Plan Document (this wiki page)  
- ✅ Test Case Document (40+ cases, A1/V1 format)  
- ✅ Bug Tracking Sheet (Excel or Jira)  
- ✅ Test Summary Report (pass/fail metrics)  
- ✅ CI/CD Test Logs (automated test executions)

---

### 10. Test Schedule

| Milestone              | Description                                  | Target Date |
|------------------------|----------------------------------------------|-------------|
| Test Plan Finalization | Scope, goals, and approach finalized         | March 30    |
| Test Case Completion   | All test cases are written and reviewed      | March 31    |
| Test Execution Phase   | Manual and automated test runs               | April 1–10  |
| Bug Fixing Sprint      | Major issues fixed by development team       | April 10–15 |
| Final QA Sign-Off      | Project approved by QA                       | April 16    |

---

**Document Version**: 1.1  
**Prepared by**: *SenseAI QA Team*  
**Last Updated**: March 28, 2025


<hr>
<p><em>Document Version: 1.1</em><br>
<em>Prepared by: SenseAI QA Team</em><br>
<em>Last Updated: March 28, 2025</em></p></body></html><!--EndFragment-->
</body>
</html>