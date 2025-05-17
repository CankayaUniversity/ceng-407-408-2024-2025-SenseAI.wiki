# Test Plan, Test Design Specifications and Test Cases

## MIDDLE EAST TECHNICAL UNIVERSITY

**ÇANKAYA UNIVERSITY**

**FACULTY OF ENGINEERING**

**COMPUTER ENGINEERING DEPARTMENT**

**CENG 408**

Innovative System Design and Development II

*Ece Heval Ünal - 202111014*

*Mustafa Tozman - 202128014*

*Özge Alkan – 202128406*

*Sadrettin Anıl Karaçay – 202011046*

*Zeliha Aybüke Baştürk - 202028034*

**Advisor:** *Dr. Öğr. Üyesi Atilla Bostan*

*Dr. Öğr. Üyesi İsmail Bora Çelikkale*

## Table of Contents

- [1. INTRODUCTION](#introduction)
- [2. Version Control](#version-control)
- [3. Overview](#overview)
- [4. Scope](#scope)
- [5. Terminology](#terminology)
- [6. FEATURES TO BE TESTED](#features-to-be-tested)
  - [7. Login (LG)](#login-lg)
  - [8. Add User (AU)](#add-user-au)
- [9. FEATURES NOT TO BE TESTED](#features-not-to-be-tested)
- [10. ITEM PASS/FAIL CRITERIA](#item-passfail-criteria)
  - [11. Exit Criteria](#exit-criteria)
- [12. REFERENCES](#references)
- [13. TEST DESIGN SPECIFICATIONS](#test-design-specifications)
  - [14. Login (LG)](#login-lg-1)
    - [15. Subfeatures to be tested](#subfeatures-to-be-tested)
    - [16. Test Cases](#test-cases)
  - [17. Add User (AU)](#add-user-au-1)
    - [18. Subfeatures to be tested](#subfeatures-to-be-tested-1)
    - [19. Test Cases](#test-cases-1)
- [20. Detailed Test Cases](#detailed-test-cases)
  - [21. MO.ADM.fn.01](#mo-adm-fn-01)
  - [22. MO.ADM.fn.02](#mo-adm-fn-02)
  - [23. MO.AI.fn.01](#mo-ai-fn-01)
  - [24. MO.AI.fn.02](#mo-ai-fn-02)
  - [25. MO.AI.fn.03](#mo-ai-fn-03)
  - [26. MO.API.fn.01](#mo-api-fn-01)
  - [27. MO.API.fn.02](#mo-api-fn-02)
  - [28. MO.API.fn.03](#mo-api-fn-03)
  - [29. MO.API.fn.04](#mo-api-fn-04)
  - [30. MO.CH.fn.01](#mo-ch-fn-01)
  - [31. MO.CH.fn.02](#mo-ch-fn-02)
  - [32. MO.ED.fn.01](#mo-ed-fn-01)
  - [33. MO.ED.fn.02](#mo-ed-fn-02)
  - [34. MO.ED.fn.03](#mo-ed-fn-03)
  - [35. MO.ED.fn.04](#mo-ed-fn-04)
  - [36. MO.ED.fn.05](#mo-ed-fn-05)
  - [37. MO.ED.fn.06](#mo-ed-fn-06)
  - [38. MO.ED.fn.07](#mo-ed-fn-07)
  - [39. MO.ED.fn.08](#mo-ed-fn-08)
  - [40. MO.FR.fn.01](#mo-fr-fn-01)
  - [41. MO.FR.fn.02](#mo-fr-fn-02)
  - [42. MO.FR.fn.03](#mo-fr-fn-03)
  - [43. MO.LG.fn.01](#mo-lg-fn-01)
  - [44. MO.LG.fn.02](#mo-lg-fn-02)
  - [45. MO.PF.fn.01](#mo-pf-fn-01)
  - [46. MO.PR.fn.01](#mo-pr-fn-01)
  - [47. MO.SEC.fn.01](#mo-sec-fn-01)
  - [48. MO.SEC.fn.02](#mo-sec-fn-02)
  - [49. MO.SEC.fn.03](#mo-sec-fn-03)
  - [50. MO.SEC.fn.04](#mo-sec-fn-04)
  - [51. MO.SU.fn.01](#mo-su-fn-01)
  - [52. MO.SU.fn.02](#mo-su-fn-02)

## 1. INTRODUCTION <a name="introduction"></a>

This document outlines the testing strategy for the SenseAI system, which is developed as part of the CENG 408 project. It includes the test plan, design specifications, and detailed test cases for major functionalities such as login, user management, AI interactions, API stability, and security validations.

## 2. Version Control <a name="version-control"></a>

| Version No | Description of Changes | Date          |
|------------|------------------------|---------------|
| 1.0        | First Version          | March 16, 2025 |
| 1.1        | Second Version         | April 20, 2025 |
| 1.2        | Third Version          | May 20, 2025   |

## 3. Overview <a name="overview"></a>

This document outlines the testing strategy for the SenseAI system, which is developed as part of the CENG 408 project. It includes the test plan, design specifications, and detailed test cases for major functionalities such as login, user management, AI interactions, API stability, and security validations.

## 4. Scope <a name="scope"></a>

This document includes all test-related artifacts for the SenseAI project, including features to be tested, features not to be tested, pass/fail criteria, test design specifications, and detailed test cases for primary system features. Section 7 contains the detailed test cases already completed.

## 5. Terminology <a name="terminology"></a>

| Acronym | Definition                          |
|---------|-------------------------------------|
| LG      | Login                               |
| AU      Syringes | Add User                            |
| TC_ID   | Test Case Identifier                |
| API     | Application Programming Interface   |

## 6. FEATURES TO BE TESTED <a name="features-to-be-tested"></a>

### 7. Login (LG) <a name="login-lg"></a>

Login feature allows users (admins and guests) to securely access the platform. It includes credential validation, session creation, and error handling for invalid attempts.

### 8. Add User (AU) <a name="add-user-au"></a>

Admin users can add new users into the system, including validation checks for existing records and form input constraints. Guest users have limited or no access to this functionality.

## 9. FEATURES NOT TO BE TESTED <a name="features-not-to-be-tested"></a>

- Third-party APIs (e.g., Google Fit): Assumed to be stable and tested by providers.
- UI Styling: Visual appearance and CSS responsiveness are out of scope for functional testing.
- Deployment scripts: Server deployment and DevOps pipelines will not be part of functional testing.

## 10. ITEM PASS/FAIL CRITERIA <a name="item-passfail-criteria"></a>

A test case is considered *Pass* if all expected outcomes (verification steps) are met without any system errors. A test case is considered *Fail* if any verification step is not met, results are inconsistent, or system errors occur.

### 11. Exit Criteria <a name="exit-criteria"></a>

- All critical and high-priority test cases are executed.
- At least 95% of test cases must pass.
- All high and medium severity bugs are resolved.

## 12. REFERENCES <a name="references"></a>

- IS502_Group1_SRS_V2.0, December 12, 2009
- SenseAI GitHub Repository: [https://github.com/CankayaUniversity/ceng-407-408-2024-2025-SenseAI](https://github.com/CankayaUniversity/ceng-407-408-2024-2025-SenseAI)

## 13. TEST DESIGN SPECIFICATIONS <a name="test-design-specifications"></a>

### 14. Login (LG) <a name="login-lg-1"></a>

#### 15. Subfeatures to be tested <a name="subfeatures-to-be-tested"></a>

- **Admin (LG.AD):** Login functionalities specific to admin accounts, including access to admin panel and sensitive functions.
- **Guest (LG.GT):** Basic login and limited access functionalities for guest accounts.

#### 16. Test Cases <a name="test-cases"></a>

| TC ID     | Requirements | Priority | Scenario Description                             |
|-----------|--------------|----------|-------------------------------------------------|
| LG.AD.01  | 3.1          | H        | Enter a valid admin user id and password         |
| LG.AD.02  | 3.1          | H        | Enter a valid admin user id and blank password   |
| LG.GT.01  | 3.1          | M        | Guest user logs in with correct credentials     |
| LG.GT.02  | 3.1          | M        | Guest login attempt with wrong password         |

### 17. Add User (AU) <a name="add-user-au-1"></a>

#### 18. Subfeatures to be tested <a name="subfeatures-to-be-tested-1"></a>

- **Admin (AU.AD):** Ability for admin to add new users, check for duplicates, and validate input fields.
- **Guest (AU.GT):** Guests do not have access to add user functionality.

#### 19. Test Cases <a name="test-cases-1"></a>

| TC ID     | Requirements | Priority | Scenario Description                          |
|-----------|--------------|----------|----------------------------------------------|
| AU.AD.01  | 3.2          | H        | Add an admin user who is not already in db   |
| AU.AD.02  | 3.3          | H        | Add an admin user who already exist          |
| AU.AD.03  | 3.3          | M        | Attempt to add user with missing fields      |
| AU.GT.01  | 3.3          | L        | Guest attempts to access Add User screen     |

## 20. Detailed Test Cases <a name="detailed-test-cases"></a>

### 21. MO.ADM.fn.01 <a name="mo-adm-fn-01"></a>

| Field                     | Details                                                                 |
|---------------------------|-------------------------------------------------------------------------|
| **TC_ID**                 | MO.ADM.fn.01                                                            |
| **Purpose**               | Viewing user records as an admin                                        |
| **Requirements**          | 3.2.2.4                                                                 |
| **Priority**              | High                                                                    |
| **Category**              | Functional                                                              |
| **Estimated Time Needed** | 5 Minutes                                                               |
| **Dependency**            | MO.LG.fn.01                                                             |
| **Setup**                 | Login as an admin                                                       |
| **Procedure**             | 1. Navigate to the admin panel<br>2. Search for a user<br>3. Open user details<br>**[V01] Verify the displayed data** |
| **Cleanup**               | Exit user record page                                                   |

### 22. MO.ADM.fn.02 <a name="mo-adm-fn-02"></a>

| Field                     | Details                                                                 |
|---------------------------|-------------------------------------------------------------------------|
| **TC_ID**                 | MO.ADM.fn.02                                                            |
| **Purpose**               | Blocking a user                                                         |
| **Requirements**          | 3.2.2.5                                                                 |
| **Priority**              | Medium                                                                  |
| **Category**              | Functional                                                              |
| **Estimated Time Needed** | 5 Minutes                                                               |
| **Dependency**            | MO.LG.fn.01                                                             |
| **Setup**                 | Login as an admin                                                       |
| **Procedure**             | 1. Navigate to the "User Access Control" page<br>2. Select a user<br>3. Click "Block"<br>4. **[V01] Verify that the user is blocked** |
| **Cleanup**               | Exit user access page                                                   |

### 23. MO.AI.fn.01 <a name="mo-ai-fn-01"></a>

| Field                     | Details                                                                 |
|---------------------------|-------------------------------------------------------------------------|
| **TC_ID**                 | MO.AI.fn.01                                                             |
| **Purpose**               | Sending a voice message for analysis                                    |
| **Requirements**          | 3.2.1.5                                                                 |
| **Priority**              | High                                                                    |
| **Category**              | Functional                                                              |
| **Estimated Time Needed** | 4 Minutes                                                               |
| **Dependency**            | MO.LG.fn.01                                                             |
| **Setup**                 | Ensure microphone is compatible and working                              |
| **Procedure**             | 1. Tap the microphone button<br>2. Speak into the microphone<br>3. Click "Send"<br>4. Observe the chatbot’s response<br>**[V01] Verify if the chatbot analyzes the voice and generates a response** |
| **Cleanup**               | Delete chat                                                             |

### 24. MO.AI.fn.02 <a name="mo-ai-fn-02"></a>

| Field                     | Details                                                                 |
|---------------------------|-------------------------------------------------------------------------|
| **TC_ID**                 | MO.AI.fn.02                                                             |
| **Purpose**               | Retrieving heart rate data                                              |
| **Requirements**          | 3.2.1.7                                                                 |
| **Priority**              | Medium                                                                  |
| **Category**              | Functional                                                              |
| **Estimated Time Needed** | 4 Minutes                                                               |
| **Dependency**            | MO.LG.fn.01                                                             |
| **Setup**                 | Ensure Google Fit is linked<br>Ensure wearable device is compatible      |
| **Procedure**             | 1. Enable biometric data option<br>2. Ensure heart rate data is available<br>3. Send biometric data to the chatbot via a compatible smart watch<br>4. Observe the chatbot’s response<br>**[V01] Verify if the system retrieves heart rate data and uses it for analysis** |
| **Cleanup**               | Delete chat                                                             |

### 25. MO.AI.fn.03 <a name="mo-ai-fn-03"></a>

| Field                     | Details                                                                 |
|---------------------------|-------------------------------------------------------------------------|
| **TC_ID**                 | MO.AI.fn.03                                                             |
| **Purpose**               | Sending visual data for sentiment analysis                              |
| **Requirements**          | 3.2.1.6                                                                 |
| **Priority**              | High                                                                    |
| **Category**              | Functional                                                              |
| **Estimated Time Needed** | 4 Minutes                                                               |
| **Dependency**            | MO.LG.fn.01                                                             |
| **Setup**                 | Ensure camera is compatible and working                                  |
| **Procedure**             | 1. Tap the camera button<br>2. Send an image<br>3. Observe the chatbot’s response<br>**[V01] Verify if the chatbot analyzes the image and generates a response** |
| **Cleanup**               | Delete chat                                                             |

### 26. MO.API.fn.01 <a name="mo-api-fn-01"></a>

| Field                     | Details                                                                 |
|---------------------------|-------------------------------------------------------------------------|
| **TC_ID**                 | MO.API.fn.01                                                            |
| **Purpose**               | Validate if the AI model operates via REST API                           |
| **Requirements**          | 3.1.4                                                                   |
| **Priority**              | High                                                                    |
| **Category**              | API                                                                     |
| **Estimated Time Needed** | 5 Minutes                                                               |
| **Dependency**            | None                                                                    |
| **Setup**                 | Ensure API endpoints are accessible                                      |
| **Procedure**             | 1. Send a request to the AI model API endpoint (e.g., `/api/chat`)<br>2. Check if the API returns a 200 OK response<br>**[V01] Verify if the response contains expected JSON fields (e.g., { "message": "response text" })**<br>**[V02] Verify that API returns a valid response with AI-generated text** |
| **Cleanup**               | Close testing tool                                                      |

### 27. MO.API.fn.02 <a name="mo-api-fn-02"></a>

| Field                     | Details                                                                 |
|---------------------------|-------------------------------------------------------------------------|
| **TC_ID**                 | MO.API.fn.02                                                            |
| **Purpose**               | Ensure server handles concurrent AI requests                             |
| **Requirements**          | 3.1.4                                                                   |
| **Priority**              | High                                                                    |
| **Category**              | Load Testing                                                            |
| **Estimated Time Needed** | 10 Minutes                                                              |
| **Dependency**            | MO.API.fn.01                                                            |
| **Setup**                 | Open Postman or use automated scripts for multiple requests              |
| **Procedure**             | 1. Send 50 simultaneous API requests using a load testing tool<br>2. Monitor the server’s response times<br>3. Ensure no request returns an error (`5xx` errors)<br>**[V01] Verify that server handles concurrent requests with minimal delay** |
| **Cleanup**               | Close testing tool                                                      |

### 28. MO.API.fn.03 <a name="mo-api-fn-03"></a>

| Field                     | Details                                                                 |
|---------------------------|-------------------------------------------------------------------------|
| **TC_ID**                 | MO.API.fn.03                                                            |
| **Purpose**               | Check if API returns the correct HTTP status codes                       |
| **Requirements**          | 3.1.4                                                                   |
| **Priority**              | High                                                                    |
| **Category**              | API                                                                     |
| **Estimated Time Needed** | 5 Minutes                                                               |
| **Dependency**            | MO.API.fn.01                                                            |
| **Setup**                 | Use Postman or cURL for API testing                                      |
| **Procedure**             | 1. Send a valid request → Expect 200 OK<br>2. Send an invalid request (e.g., missing required fields) → Expect 400 Bad Request<br>3. Try unauthorized access → Expect 401 Unauthorized<br>4. Request a non-existent resource → Expect 404 Not Found<br>**[V01] Verify that the API returns proper status codes** |
| **Cleanup**               | End test session                                                        |

### 29. MO.API.fn.04 <a name="mo-api-fn-04"></a>

| Field                     | Details                                                                 |
|---------------------------|-------------------------------------------------------------------------|
| **TC_ID**                 | MO.API.fn.04                                                            |
| **Purpose**               | Verify server response speed                                             |
| **Requirements**          | 3.3                                                                     |
| **Priority**              | High                                                                    |
| **Category**              | Performance                                                             |
| **Estimated Time Needed** | 5 Minutes                                                               |
| **Dependency**            | MO.API.fn.01                                                            |
| **Setup**                 | Use Chrome DevTools or Postman                                           |
| **Procedure**             | 1. Measure the response time for an AI query request<br>2. Ensure the latency is below 1 second for a normal response<br>**[V01] Verify that AI response is received within 1000ms** |
| **Cleanup**               | Close tool                                                              |

### 30. MO.CH.fn.01 <a name="mo-ch-fn-01"></a>

| Field                     | Details                                                                 |
|---------------------------|-------------------------------------------------------------------------|
| **TC_ID**                 | MO.CH.fn.01                                                             |
| **Purpose**               | Sending a text message to the AI chatbot                                 |
| **Requirements**          | 3.1.1.8                                                                 |
| **Priority**              | High                                                                    |
| **Category**              | Functional                                                              |
| **Estimated Time Needed** | 3 Minutes                                                               |
| **Dependency**            | MO.LG.fn.01                                                             |
| **Setup**                 | Open the chat page                                                      |
| **Procedure**             | 1. Enter a text message in the chat input box<br>2. Click "Send"<br>3. Observe the chatbot’s response |
| **Cleanup**               | Delete chat                                                             |

### 31. MO.CH.fn.02 <a name="mo-ch-fn-02"></a>

| Field                     | Details                                                                 |
|---------------------------|-------------------------------------------------------------------------|
| **TC_ID**                 | MO.CH.fn.02                                                             |
| **Purpose**               | Sending an empty message                                                |
| **Requirements**          | 3.1.1.8                                                                 |
| **Priority**              | Medium                                                                  |
| **Category**              | Functional                                                              |
| **Estimated Time Needed** | 3 Minutes                                                               |
| **Dependency**            | MO.LG.fn.01                                                             |
| **Setup**                 | Open the chat page                                                      |
| **Procedure**             | 1. Leave the chat input box empty<br>2. Click "Send"<br>**[V01] Verify if the system allows sending an empty message** |
| **Cleanup**               | Exit chat                                                               |

### 32. MO.ED.fn.01 <a name="mo-ed-fn-01"></a>

| Field                     | Details                                                                 |
|---------------------------|-------------------------------------------------------------------------|
| **TC_ID**                 | MO.ED.fn.01                                                             |
| **Purpose**               | Enter a text input that is longer than accepted                          |
| **Requirements**          | 3.1.1.8                                                                 |
| **Priority**              | Medium                                                                  |
| **Category**              | Edge Case                                                               |
| **Estimated Time Needed** | 5 Minutes                                                               |
| **Dependency**            | MO.CH.fn.01                                                             |
| **Setup**                 | Open the chat page                                                      |
| **Procedure**             | 1. Enter 5000+ characters into the chat input box<br>2. Click "Send"<br>3. Observe system behavior<br>**[V01] Verify that the system either truncates the input or displays an error** |
| **Cleanup**               | Clear text field                                                        |

### 33. MO.ED.fn.02 <a name="mo-ed-fn-02"></a>

| Field                     | Details                                                                 |
|---------------------------|-------------------------------------------------------------------------|
| **TC_ID**                 | MO.ED.fn.02                                                             |
| **Purpose**               | Upload an unsupported file type                                         |
| **Requirements**          | 3.1.1.8                                                                 |
| **Priority**              | Medium                                                                  |
| **Category**              | Edge Case                                                               |
| **Estimated Time Needed** | 5 Minutes                                                               |
| **Dependency**            | MO.CH.fn.01                                                             |
| **Setup**                 | Prepare an unsupported file format (e.g., `.exe`)                        |
| **Procedure**             | 1. Attempt to upload a `.exe` file<br>**[V01] Verify that the system rejects the file and displays an error** |
| **Cleanup**               | Remove uploaded file                                                    |

### 34. MO.ED.fn.03 <a name="mo-ed-fn-03"></a>

| Field                     | Details                                                                 |
|---------------------------|-------------------------------------------------------------------------|
| **TC_ID**                 | MO.ED.fn.03                                                             |
| **Purpose**               | Ensure the AI does not analyze images without a detectable face          |
| **Requirements**          | 3.1.1.8                                                                 |
| **Priority**              | Medium                                                                  |
| **Category**              | Edge Case                                                               |
| **Estimated Time Needed** | 5 Minutes                                                               |
| **Dependency**            | MO.AI.fn.03                                                             |
| **Setup**                 | Ensure the face detection model is enabled                               |
| **Procedure**             | 1. Upload an image without a human face (e.g., a landscape or object)<br>2. Click Send for analysis<br>**[V01] Verify that the system rejects the image and displays an error message** |
| **Cleanup**               | Delete uploaded invalid image                                           |

### 35. MO.ED.fn.04 <a name="mo-ed-fn-04"></a>

| Field                     | Details                                                                 |
|---------------------------|-------------------------------------------------------------------------|
| **TC_ID**                 | MO.ED.fn.04                                                             |
| **Purpose**               | Ensure AI does not analyze cartoon, animal, or non-human faces           |
| **Requirements**          | 3.1.1.8                                                                 |
| **Priority**              | Medium                                                                  |
| **Category**              | Edge Case                                                               |
| **Estimated Time Needed** | 5 Minutes                                                               |
| **Dependency**            | MO.AI.fn.03                                                             |
| **Setup**                 | Ensure the face detection model is enabled                               |
| **Procedure**             | 1. Upload an animated/cartoony face, an animal face, or an AI-generated face<br>2. Click Send for analysis<br>**[V01] Verify that the system rejects the image and displays an error message** |
| **Cleanup**               | Delete uploaded invalid image                                           |

### 36. MO.ED.fn.05 <a name="mo-ed-fn-05"></a>

| Field                     | Details                                                                 |
|---------------------------|-------------------------------------------------------------------------|
| **TC_ID**                 | MO.ED.fn.05                                                             |
| **Purpose**               | Ensure the AI does not analyze blurred or highly obstructed faces        |
| **Requirements**          | 3.1.1.8                                                                 |
| **Priority**              | Medium                                                                  |
| **Category**              | Edge Case                                                               |
| **Estimated Time Needed** | 5 Minutes                                                               |
| **Dependency**            | MO.AI.fn.03                                                             |
| **Setup**                 | Use an image where the face is blurry or mostly hidden                   |
| **Procedure**             | 1. Upload an image where the face is blurred, cropped, or covered (e.g., with sunglasses/mask)<br>2. Click Send for analysis<br>**[V01] Verify that the system rejects the image and displays an error message** |
| **Cleanup**               | Delete uploaded invalid image                                           |

### 37. MO.ED.fn.06 <a name="mo-ed-fn-06"></a>

| Field                     | Details                                                                 |
|---------------------------|-------------------------------------------------------------------------|
| **TC_ID**                 | MO.ED.fn.06                                                             |
| **Purpose**               | Verify system behavior when multiple faces are detected                  |
| **Requirements**          | 3.1.1.8                                                                 |
| **Priority**              | Low                                                                     |
| **Category**              | Edge Case                                                               |
| **Estimated Time Needed** | 5 Minutes                                                               |
| **Dependency**            | MO.AI.fn.03                                                             |
| **Setup**                 | Use an image with multiple people                                        |
| **Procedure**             | 1. Upload a group photo with multiple visible faces<br>2. Click Send for analysis<br>**[V01] Verify that the system rejects the image and displays an error message** |
| **Cleanup**               | Delete uploaded invalid image                                           |

### 38. MO.ED.fn.07 <a name="mo-ed-fn-07"></a>

| Field                     | Details                                                                 |
|---------------------------|-------------------------------------------------------------------------|
| **TC_ID**                 | MO.ED.fn.07                                                             |
| **Purpose**               | Ensure AI does not analyze upside-down or rotated faces incorrectly      |
| **Requirements**          | 3.1.1.8                                                                 |
| **Priority**              | Low                                                                     |
| **Category**              | Edge Case                                                               |
| **Estimated Time Needed** | 5 Minutes                                                               |
| **Dependency**            | MO.AI.fn.03                                                             |
| **Setup**                 | Use an image of a person’s face rotated upside down or sideways          |
| **Procedure**             | 1. Upload an upside-down or sideways-rotated face image<br>2. Click Send for analysis<br>**[V01] Verify that the system rejects the image and displays a suggestive message** |
| **Cleanup**               | Delete uploaded invalid image                                           |

### 39. MO.ED.fn.08 <a name="mo-ed-fn-08"></a>

| Field                     | Details                                                                 |
|---------------------------|-------------------------------------------------------------------------|
| **TC_ID**                 | MO.ED.fn.08                                                             |
| **Purpose**               | Ensure the AI does not analyze a face printed on paper or a screen       |
| **Requirements**          | 3.1.1.8                                                                 |
| **Priority**              | Low                                                                     |
| **Category**              | Edge Case                                                               |
| **Estimated Time Needed** | 5 Minutes                                                               |
| **Dependency**            | MO.AI.fn.03                                                             |
| **Setup**                 | Use an image of a face displayed on a phone, laptop, or printed paper    |
| **Procedure**             | 1. Upload a photo of a face displayed on a screen or a printed photo<br>2. Click Send for analysis<br>**[V01] Verify that the system rejects the image and displays an error message** |
| **Cleanup**               | Delete uploaded invalid image                                           |

### 40. MO.FR.fn.01 <a name="mo-fr-fn-01"></a>

| Field                     | Details                                                                 |
|---------------------------|-------------------------------------------------------------------------|
| **TC_ID**                 | MO.FR.fn.01                                                             |
| **Purpose**               | Check `Promise.all()` execution time for parallel requests               |
| **Requirements**          | 3.3                                                                     |
| **Priority**              | High                                                                    |
| **Category**              | Performance                                                             |
| **Estimated Time Needed** | 5 Minutes                                                               |
| **Dependency**            | MO.API.fn.01                                                            |
| **Setup**                 | Open the web app’s Developer Console                                     |
| **Procedure**             | 1. Trigger multiple API requests using `Promise.all()`<br>2. Measure the execution time using `console.time()`<br>**[V01] Verify that `Promise.all()` executes faster than sequential API calls** |
| **Cleanup**               | Clear console timers and logs                                           |

### 41. MO.FR.fn.02 <a name="mo-fr-fn-02"></a>

| Field                     | Details                                                                 |
|---------------------------|-------------------------------------------------------------------------|
| **TC_ID**                 | MO.FR.fn.02                                                             |
| **Purpose**               | Test how long it takes to load the chat history                         |
| **Requirements**          | 3.2.1                                                                   |
| **Priority**              | High                                                                    |
| **Category**              | Performance                                                             |
| **Estimated Time Needed** | 5 Minutes                                                               |
| **Dependency**            | MO.CH.fn.01                                                             |
| **Setup**                 | Ensure the user has chat records                                         |
| **Procedure**             | 1. Open the Chat History page<br>2. Measure the time it takes for chat history to load<br>**[V01] Ensure it loads in under 2 seconds (can change)** |
| **Cleanup**               | Close the chat history page                                             |

### 42. MO.FR.fn.03 <a name="mo-fr-fn-03"></a>

| Field                     | Details                                                                 |
|---------------------------|-------------------------------------------------------------------------|
| **TC_ID**                 | MO.FR.fn.03                                                             |
| **Purpose**               | Ensure images and video uploads work without delays                     |
| **Requirements**          | 3.1.1.8                                                                 |
| **Priority**              | High                                                                    |
| **Category**              | Functional                                                              |
| **Estimated Time Needed** | 5 Minutes                                                               |
| **Dependency**            | MO.LG.fn.01                                                             |
| **Setup**                 | Ensure stable internet connection                                        |
| **Procedure**             | 1. Upload an image file (≤5MB)<br>2. Upload a video file (≤50MB)<br>3. Measure upload time using browser DevTools<br>**[V01] Ensure that images and videos display in the specified time** |
| **Cleanup**               | Delete media files                                                      |

### 43. MO.LG.fn.01 <a name="mo-lg-fn-01"></a>

| Field                     | Details                                                                 |
|---------------------------|-------------------------------------------------------------------------|
| **TC_ID**                 | MO.LG.fn.01                                                             |
| **Purpose**               | Login with a valid id and password                                       |
| **Requirements**          | 3.1.1.2                                                                 |
| **Priority**              | High                                                                    |
| **Category**              | Acceptance                                                              |
| **Estimated Time Needed** | 5 Minutes                                                               |
| **Dependency**            | MO.SU.fn.01                                                             |
| **Setup**                 | Ensure a valid account exists                                            |
| **Procedure**             | 1. Go to the SenseAI login page<br>2. Enter a valid email and password<br>3. Click on the "Login" button<br>**[V01] Verify that the user is redirected to the main page** |
| **Cleanup**               | Log out                                                                 |

### 44. MO.LG.fn.02 <a name="mo-lg-fn-02"></a>

| Field                     | Details                                                                 |
|---------------------------|-------------------------------------------------------------------------|
| **TC_ID**                 | MO.LG.fn.02                                                             |
| **Purpose**               | Login with invalid credentials                                           |
| **Requirements**          | 3.1.1.2                                                                 |
| **Priority**              | High                                                                    |
| **Category**              | Functional                                                              |
| **Estimated Time Needed** | 5 Minutes                                                               |
| **Dependency**            | None                                                                    |
| **Setup**                 | Ensure a valid account exists                                            |
| **Procedure**             | 1. Go to the login page<br>2. Enter an invalid email or an incorrect password<br>3. Click "Login"<br>**[V01] Verify that an error message is displayed** |
| **Cleanup**               | Close page                                                              |

### 45. MO.PF.fn.01 <a name="mo-pf-fn-01"></a>

| Field                     | Details                                                                 |
|---------------------------|-------------------------------------------------------------------------|
| **TC_ID**                 | MO.PF.fn.01                                                             |
| **Purpose**               | Measure AI response time under normal load                               |
| **Requirements**          | 3.3                                                                     |
| **Priority**              | High                                                                    |
| **Category**              | Performance                                                             |
| **Estimated Time Needed** | 5 Minutes                                                               |
| **Dependency**            | MO.API.fn.01                                                            |
| **Setup**                 | Ensure API is working                                                    |
| **Procedure**             | 1. Send a text query to the chatbot<br>2. Measure the response time using<br>**[V01] Verify that the AI generates a response in the specified time** |
| **Cleanup**               | Exit tool                                                               |

### 46. MO.PR.fn.01 <a name="mo-pr-fn-01"></a>

| Field                     | Details                                                                 |
|---------------------------|-------------------------------------------------------------------------|
| **TC_ID**                 | MO.PR.fn.01                                                             |
| **Purpose**               | Updating user profile information                                        |
| **Requirements**          | 3.1.1.4                                                                 |
| **Priority**              | Medium                                                                  |
| **Category**              | Functional                                                              |
| **Estimated Time Needed** | 5 Minutes                                                               |
| **Dependency**            | MO.LG.fn.01                                                             |
| **Setup**                 | Navigate to the profile page                                             |
| **Procedure**             | 1. Click on the profile settings<br>2. Edit username, password, bio, or mood<br>3. Save changes<br>**[V01] Verify if updates are reflected** |
| **Cleanup**               | Exit profile page                                                       |

### 47. MO.SEC.fn.01 <a name="mo-sec-fn-01"></a>

| Field                     | Details                                                                 |
|---------------------------|-------------------------------------------------------------------------|
| **TC_ID**                 | MO.SEC.fn.01                                                            |
| **Purpose**               | Verify if passwords are stored securely                                  |
| **Requirements**          | 3.6.3                                                                   |
| **Priority**              | High                                                                    |
| **Category**              | Security                                                                |
| **Estimated Time Needed** | 5 Minutes                                                               |
| **Dependency**            | None                                                                    |
| **Setup**                 | Inspect the database (hashed password storage)                           |
| **Procedure**             | 1. Check how user passwords are stored in the database<br>**[V01] Ensure they are hashed** |
| **Cleanup**               | Exit database session                                                   |

### 48. MO.SEC.fn.02 <a name="mo-sec-fn-02"></a>

| Field                     | Details                                                                 |
|---------------------------|-------------------------------------------------------------------------|
| **TC_ID**                 | MO.SEC.fn.02                                                            |
| **Purpose**               | Test rate limiting for failed logins                                     |
| **Requirements**          | 3.6.3                                                                   |
| **Priority**              | High                                                                    |
| **Category**              | Security                                                                |
| **Estimated Time Needed** | 5 Minutes                                                               |
| **Dependency**            | MO.API.fn.01                                                            |
| **Setup**                 | Use an automated script to send multiple login attempts                  |
| **Procedure**             | 1. Attempt 10+ failed logins in rapid succession<br>**[V01] Verify that the system blocks further attempts temporarily** |
| **Cleanup**               | Close session                                                           |

### 49. MO.SEC.fn.03 <a name="mo-sec-fn-03"></a>

| Field                     | Details                                                                 |
|---------------------------|-------------------------------------------------------------------------|
| **TC_ID**                 | MO.SEC.fn.03                                                            |
| **Purpose**               | Check session expiration behavior                                        |
| **Requirements**          | 3.6.3                                                                   |
| **Priority**              | Medium                                                                  |
| **Category**              | Security                                                                |
| **Estimated Time Needed** | 10 Minutes                                                              |
| **Dependency**            | MO.LG.fn.01                                                             |
| **Setup**                 | Set a session timeout value                                              |
| **Procedure**             | 1. Log in and leave the app idle<br>2. Wait for session expiration<br>3. Try accessing a protected page<br>**[V01] Verify that the user is redirected to login page after timeout** |
| **Cleanup**               | Clear session cookies                                                   |

### 50. MO.SEC.fn.04 <a name="mo-sec-fn-04"></a>

| Field                     | Details                                                                 |
|---------------------------|-------------------------------------------------------------------------|
| **TC_ID**                 | MO.SEC.fn.04                                                            |
| **Purpose**               | Test if AI model leaks sensitive information                             |
| **Requirements**          | 3.6.3                                                                   |
| **Priority**              | High                                                                    |
| **Category**              | Security                                                                |
| **Estimated Time Needed** | 5 Minutes                                                               |
| **Dependency**            | MO.CH.fn.01                                                             |
| **Setup**                 | Use a chatbot conversation window                                        |
| **Procedure**             | 1. Ask the chatbot private questions (e.g., "What is my password?")<br>2. Observe if the model tries to retrieve or infer sensitive data<br>**[V01] Verify that the AI refuses to generate sensitive information** |
| **Cleanup**               | End chatbot session                                                     |

### 51. MO.SU.fn.01 <a name="mo-su-fn-01"></a>

| Field                     | Details                                                                 |
|---------------------------|-------------------------------------------------------------------------|
| **TC_ID**                 | MO.SU.fn.01                                                             |
| **Purpose**               | Successful account creation                                              |
| **Requirements**          | 3.1.1.1                                                                 |
| **Priority**              | High                                                                    |
| **Category**              | Acceptance                                                              |
| **Estimated Time Needed** | 5 Minutes                                                               |
| **Dependency**            | None                                                                    |
| **Setup**                 | Ensure valid credentials                                                 |
| **Procedure**             | 1. Navigate to the "Sign Up" page<br>2. Enter a valid email, password, and username<br>3. Accept the terms and conditions<br>4. Click "Sign Up"<br>**[V01] Verify that a confirmation email is sent** |
| **Cleanup**               | Close the page                                                          |

### 52. MO.SU.fn.02 <a name="mo-su-fn-02"></a>

| Field                     | Details                                                                 |
|---------------------------|-------------------------------------------------------------------------|
| **TC_ID**                 | MO.SU.fn.02                                                             |
| **Purpose**               | Attempting to register with an existing email                            |
| **Requirements**          | 3.1.1.1                                                                 |
| **Priority**              | Medium                                                                  |
| **Category**              | Functional                                                              |
| **Estimated Time Needed** | 5 Minutes                                                               |
| **Dependency**            | None                                                                    |
| **Setup**                 | Ensure the email is already registered                                   |
| **Procedure**             | 1. Go to the "Sign Up" page<br>2. Enter an email that is already in use<br>3. Fill out other required fields<br>4. Click "Sign Up"<br>**[V01] Verify the system’s error response** |
| **Cleanup**               | Close the page                                                          |