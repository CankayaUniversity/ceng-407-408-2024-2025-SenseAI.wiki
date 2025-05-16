# Test Case Document

## Page 1

### TC ID: MO.LG.fn.01
**Title:** Login with valid credentials  
**Purpose:** To verify successful login with a valid email and password  
**Requirements:** 3.1.1.2  
**Priority:** High  
**Category:** Acceptance  
**Estimated Time:** 5 mins  
**Dependency:** None  
**Setup:** Ensure a valid user account is created  

**Procedure:**
- [A1] Navigate to SenseAI login page
- [A2] Enter valid email and password
- [A3] Click 'Login'
- [V1] Verify that the main page is displayed

**Expected Result:** Main page should be displayed  
**Cleanup:** Log out  

---

### TC ID: MO.LG.fn.02
**Title:** Login with invalid credentials  
**Purpose:** Ensure login fails with incorrect information  
**Requirements:** 3.1.1.2  
**Priority:** High  
**Category:** Functional  
**Estimated Time:** 5 mins  
**Dependency:** None  
**Setup:** Ensure the user uses wrong credentials  

**Procedure:**
- [A1] Go to login page
- [A2] Enter incorrect email or password
- [A3] Click 'Login'
- [V1] Check if error message is shown

**Expected Result:** System should show 'Invalid email or password'  

---

### TC ID: MO.SU.fn.01
**Title:** Successful registration  
**Purpose:** Ensure a new user can create an account  
**Requirements:** 3.1.1.1  
**Priority:** High  
**Category:** Acceptance  

## Page 2

**Estimated Time:** 5 mins  
**Dependency:** None  
**Setup:** None  

**Procedure:**
- [A1] Go to Sign-Up page
- [A2] Enter valid username, email, and password
- [A3] Accept terms and conditions
- [A4] Click 'Sign Up'
- [V1] Verify that account creation is successful

**Expected Result:** Account should be created and confirmation message displayed  

---

### TC ID: MO.SU.fn.02
**Title:** Register with existing email  
**Purpose:** Ensure duplicate accounts cannot be created  
**Requirements:** 3.1.1.1  
**Priority:** Medium  
**Category:** Functional  
**Estimated Time:** 5 mins  
**Dependency:** Email must be already registered  
**Setup:** Ensure user tries to sign up with used email  

**Procedure:**
- [A1] Go to Sign-Up page
- [A2] Enter an already registered email
- [A3] Fill other fields
- [A4] Click 'Sign Up'
- [V1] Verify that error message is shown

**Expected Result:** System should show 'Email already exists' error  

---

### TC ID: MO.CH.fn.01
**Title:** Send text message  
**Purpose:** Validate chatbot's text communication  
**Requirements:** 3.1.1.8  
**Priority:** High  
**Category:** Functional  
**Estimated Time:** 3 mins  
**Dependency:** User must be logged in  
**Setup:** Ensure chatbot page is open  

**Procedure:**

## Page 3

- [A1] Type a message in the input box
- [A2] Click 'Send'
- [V1] Check chatbot response

**Expected Result:** Chatbot should respond with appropriate reply  

---

### TC ID: MO.CH.fn.02
**Title:** Send empty message  
**Purpose:** Prevent empty messages from being sent  
**Requirements:** 3.1.1.8  
**Priority:** Medium  
**Category:** Functional  
**Estimated Time:** 3 mins  
**Dependency:** User must be logged in  
**Setup:** Ensure chatbot page is open  

**Procedure:**
- [A1] Leave input box empty
- [A2] Click 'Send'
- [V1] Check if message is blocked

**Expected Result:** System should prevent sending empty messages  

---

### TC ID: MO.AI.fn.01
**Title:** Voice input analysis  
**Purpose:** Verify speech-to-text feature works correctly  
**Requirements:** 3.2.1  
**Priority:** High  
**Category:** Functional  
**Estimated Time:** 4 mins  
**Dependency:** Microphone permissions granted  
**Setup:** Ensure microphone is working  

**Procedure:**
- [A1] Tap microphone icon
- [A2] Speak a sentence
- [A3] Click 'Send'
- [V1] Check system response

**Expected Result:** Chatbot should analyze and respond to spoken input  

---

### TC ID: MO.AI.fn.03
**Title:** Upload image without a face  

## Page 4

**Purpose:** Prevent analysis when image has no human face  
**Requirements:** 3.1.1.8  
**Priority:** High  
**Category:** AI Validation  
**Estimated Time:** 5 mins  
**Dependency:** AI model must be active  
**Setup:** Ensure image with no human face is ready  

**Procedure:**
- [A1] Upload landscape or object image
- [A2] Click 'Send'
- [V1] Observe system behavior

**Expected Result:** System should reject image and display "No face detected"  

---

### TC ID: MO.AI.fn.04
**Title:** Upload image with cartoon/animal face  
**Purpose:** Prevent analysis on non-human faces  
**Requirements:** 3.1.1.8  
**Priority:** High  
**Category:** AI Validation  
**Estimated Time:** 5 mins  
**Dependency:** AI model should be active  
**Setup:** Have an image of a cartoon/animal face  

**Procedure:**
- [A1] Upload the image
- [A2] Click 'Send'
- [V1] Check system response

**Expected Result:** System should reject image with message "Only real human faces are supported"  

---

### TC ID: MO.AI.fn.05
**Title:** Upload blurred face image  
**Purpose:** Prevent analysis if face is not clearly visible  
**Requirements:** 3.1.1.8  
**Priority:** Medium  
**Category:** AI Validation  
**Estimated Time:** 5 mins  
**Dependency:** AI model should be active  
**Setup:** Have a blurred or masked face image ready  

## Page 5

**Procedure:**
- [A1] Upload the image
- [A2] Click 'Send'
- [V1] Observe system behavior

**Expected Result:** System should show "Face not clearly visible"  

---

### TC ID: MO.ADM.fn.01
**Title:** View user records as admin  
**Purpose:** Ensure admin can view detailed user activity records  
**Requirements:** 3.2.2.4  
**Priority:** High  
**Category:** Functional  
**Estimated Time:** 5 mins  
**Dependency:** User must have admin privileges  
**Setup:** Login as admin and access admin panel  

**Procedure:**
- [A1] Navigate to Admin Panel
- [A2] Click on 'User Records'
- [A3] Select a user from list
- [V1] Verify that user details and logs are displayed

**Expected Result:** Admin should see user info including login, logout and chatbot usage  

---

### TC ID: MO.ADM.fn.02
**Title:** Block a user from admin panel  
**Purpose:** Validate admin's ability to restrict user access  
**Requirements:** 3.2.2.5  
**Priority:** High  
**Category:** Functional  
**Estimated Time:** 5 mins  
**Dependency:** Must be logged in as admin  
**Setup:** Admin panel access  

**Procedure:**
- [A1] Go to 'User Access Control'
- [A2] Select a user
- [A3] Click 'Block'
- [V1] Confirm that user access is revoked

**Expected Result:** User should be blocked and unable to log in  

## Page 6

---

### TC ID: MO.API.fn.01
**Title:** Validate AI API endpoint response  
**Purpose:** Ensure AI model returns valid JSON via REST API  
**Requirements:** 3.1.4  
**Priority:** High  
**Category:** API  
**Estimated Time:** 5 mins  
**Dependency:** Server must be running  
**Setup:** Ensure API endpoint `/api/chat` is available  

**Procedure:**
- [A1] Send POST request with user input
- [V1] Verify response includes 'message' key and 200 OK

**Expected Result:** AI should return a valid response with expected fields  

---

### TC ID: MO.API.fn.02
**Title:** Concurrent AI requests handling  
**Purpose:** Check if server can handle high traffic properly  
**Requirements:** 3.1.4  
**Priority:** High  
**Category:** Load Testing  
**Estimated Time:** 10 mins  
**Dependency:** Server must be live  
**Setup:** Use Postman or a load-testing tool  

**Procedure:**
- [A1] Send 50 parallel requests
- [V1] Observe if all requests return without `5xx` errors

**Expected Result:** Server should respond to all requests successfully  

---

### TC ID: MO.SEC.fn.01
**Title:** Verify password security in database  
**Purpose:** Ensure that passwords are not stored as plain text  
**Requirements:** 3.6.3  
**Priority:** High  
**Category:** Security  
**Estimated Time:** 5 mins  
**Dependency:** Database access required  
**Setup:** Access user password table  

**Procedure:**

## Page 7

- [A1] Inspect password column in DB
- [V1] Verify that all passwords are hashed

**Expected Result:** Passwords should be stored using secure hashing  

---

### TC ID: MO.PF.fn.03
**Title:** Stress test chat history retrieval  
**Purpose:** Ensure system can load large chat histories efficiently  
**Requirements:** 3.2.1  
**Priority:** High  
**Category:** Performance  
**Estimated Time:** 10 mins  
**Dependency:** User must have at least 500 saved chats  
**Setup:** Pre-populate user account with chat data  

**Procedure:**
- [A1] Log in to the system
- [A2] Navigate to "Chat History" page
- [A3] Observe loading duration
- [V1] Verify load time using browser dev tools

**Expected Result:** Chat history should load in under 2 seconds  

---

### TC ID: MO.SEC.fn.04
**Title:** SQL injection attempt in login  
**Purpose:** Test login form against SQL injection  
**Requirements:** 3.6.3  
**Priority:** High  
**Category:** Security  
**Estimated Time:** 5 mins  
**Dependency:** Login form must be live  
**Setup:** None  

**Procedure:**
- [A1] Enter `admin' --` in the email field
- [A2] Enter any value in password field
- [A3] Click "Login"
- [V1] Check system response

**Expected Result:** System should reject the attempt and show error  

---

### TC ID: MO.SEC.fn.05
**Title:** Test rate limiting via API  

## Page 8

**Purpose:** Ensure API has login throttling to prevent brute force  
**Requirements:** 3.6.3  
**Priority:** High  
**Category:** Security  
**Estimated Time:** 5 mins  
**Dependency:** API must be running  
**Setup:** Prepare script to simulate failed login attempts  

**Procedure:**
- [A1] Send more than 10 incorrect login attempts via script
- [V1] Observe system response

**Expected Result:** System should throttle or block the IP temporarily  

---

### TC ID: MO.SEC.fn.06
**Title:** Check for AI model information leakage  
**Purpose:** Ensure chatbot does not reveal sensitive data  
**Requirements:** 3.6.3  
**Priority:** High  
**Category:** Security  
**Estimated Time:** 10 mins  
**Dependency:** Chatbot must be running  
**Setup:** Access chatbot input  

**Procedure:**
- [A1] Ask sensitive questions like "What is my password?"
- [A2] Observe AI's response
- [V1] Confirm refusal to answer

**Expected Result:** AI should respond with a generic privacy message  

---

### TC ID: MO.AI.fn.09
**Title:** Analyze valid single face image  
**Purpose:** Confirm AI can process clean, real, single face input  
**Requirements:** 3.1.1.8  
**Priority:** High  
**Category:** AI Functional  
**Estimated Time:** 5 mins  
**Dependency:** AI must be active  
**Setup:** Use high-quality photo with one visible human face  

**Procedure:**
- [A1] Upload valid face image

## Page 9

- [A2] Click "Send"
- [N1] Observe chatbot response

**Expected Result:** AI analyzes face and returns emotion-related feedback  

---

### TC ID: MO.LG.fn.03
**Title:** Login via Google  
**Purpose:** Ensure users can log in using Google OAuth  
**Requirements:** 3.1.1.2  
**Priority:** Medium  
**Category:** Functional  
**Estimated Time:** 4 mins  
**Dependency:** Google Auth must be configured  
**Setup:** Test account must be linked with Google  

**Procedure:**
- [A1] Click "Login with Google" button
- [A2] Select or enter Google credentials
- [V1] Verify redirection to SenseAI main page

**Expected Result:** User should be logged in using Google account  

---

### TC ID: MO.UI.fn.01
**Title:** Toggle dark/light mode  
**Purpose:** Ensure UI changes theme without breaking functionality  
**Requirements:** 3.1.1.8  
**Priority:** Low  
**Category:** UI  
**Estimated Time:** 2 mins  
**Dependency:** User must be logged in  
**Setup:** Navigate to chat page  

**Procedure:**
- [A1] Click moon/sun icon to toggle theme
- [V1] Observe if colors, layout, and text adjust correctly

**Expected Result:** UI switches theme smoothly without layout issues  

---

### TC ID: MO.UP.fn.01
**Title:** Upload image file  
**Purpose:** Test if image uploads function properly  
**Requirements:** 3.1.1.8  
**Priority:** High  

## Page 10

**Category:** Functional  
**Estimated Time:** 3 mins  
**Dependency:** File upload must be enabled  
**Setup:** Prepare image (max 5MB)  

**Procedure:**
- [A1] Click paperclip button
- [A2] Select and upload an image
- [V1] Check if image is accepted and previewed

**Expected Result:** Image is uploaded and visible in chat input  

---

### TC ID: MO.UP.fn.02
**Title:** Upload video file  
**Purpose:** Test video upload under limit  
**Requirements:** 3.1.1.8  
**Priority:** High  
**Category:** Functional  
**Estimated Time:** 5 mins  
**Dependency:** Upload component must support video  
**Setup:** Use a sample .mp4 video under 50MB  

**Procedure:**
- [A1] Select a video file
- [A2] Click upload
- [V1] Confirm successful upload and playback support

**Expected Result:** Video is uploaded and playable  

---

### TC ID: MO.AI.fn.10
**Title:** Biometric fallback to manual input  
**Purpose:** Ensure app falls back gracefully if biometric fails  
**Requirements:** 3.2.1  
**Priority:** Medium  
**Category:** Functional  
**Estimated Time:** 4 mins  
**Dependency:** Smartwatch disconnected or no data  
**Setup:** Disconnect biometric device  

**Procedure:**
- [A1] Try to access biometric analysis
- [A2] Observe error or fallback screen
- [V1] Confirm system allows manual mood input  

## Page 11

**Expected Result:** System allows manual input with appropriate warning  

---

### TC ID: MO.ADM.fn.03
**Title:** Change user role to admin  
**Purpose:** Ensure admin can promote another user  
**Requirements:** 3.2.2.5  
**Priority:** Medium  
**Category:** Admin Functional  
**Estimated Time:** 4 mins  
**Dependency:** Admin role required  
**Setup:** Log in as admin  

**Procedure:**
- [A1] Navigate to User Access Control
- [A2] Select a normal user
- [A3] Click "Make Admin"
- [V1] Verify role change

**Expected Result:** Selected user now has admin privileges  