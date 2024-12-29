1 Introduction
==============

1.1 Purpose
-----------

    The purpose of this Software Requirements Specification (SRS) is to provide a comprehensive overview of the functional and non-functional requirements for the **SenseAI** project. This document serves as a foundational guide for the design, development, and deployment of the application. It ensures all stakeholders have a shared understanding of the system's objectives and specifications while reducing ambiguity and promoting consistency during the project's lifecycle.

The primary audience for this SRS includes:

● **Development Team:** To implement the features and functionality outlined in the requirements.

● **Project Stakeholders:** To ensure the application aligns with business objectives and user needs.

● **Quality Assurance Team:** To validate that the system meets the specified requirements.

● **End-User Representatives:** To provide feedback and confirm the application addresses their expectations.

● **Future Developers/Maintainers:** To understand the original design and purpose for updates or maintenance.

This document is designed to be accessible and useful for both technical and non-technical stakeholders.

1.2 Scope
---------

      The software product to be developed is **SenseAI**, a mobile psychology chatbot application designed to analyze emotional states and assist users in managing their mental well-being.

**What SenseAI will do:**

● **Camera Integration:** Analyze facial expressions to interpret the user's emotional state.

● **Speech-to-Text (STT):** Convert user speech to text for processing by the AI.

● **Heart Rate Monitoring:** Retrieve BPM data from connected smartwatches for additional mood analysis. (Google Fit will be utilised to achieve this)

● **Chatbot Support:** Provide AI-driven conversational support to guide users through mental wellness strategies.

● **Recommendations:** Offer personalized activities or content based on user mood and inputs.

**What SenseAI will not do:**

● SenseAI will not replace professional therapy sessions.

**Application Benefits and Goals:**

SenseAI is targeted at individuals seeking a convenient, AI-powered companion for mental health support. It aims to:

● Improve accessibility to basic mental wellness tools.

● Provide emotional feedback and personalized suggestions.

● Leverage non-invasive biometric data to enhance user experience.

● Deliver a user-friendly interface for seamless interaction.

● Ensure data security and user privacy.

1.3 Definitions, acronyms, and abbreviations
--------------------------------------------

| Term | Description |
| -------- | ------- |
|AI |Artificial Intelligence|
|CBT|Cognitive Behavioral Therapy|
|CNN|Convolutional Neural Network|
|DBMS|Database Management System|
|HA|High Availability|
|NLP|Natural Language Processing|
|SRS|Software Requirements Specification|

1.4 References
--------------

  See 4. References section.

1.5 Overview
------------

This SRS contains a comprehensive explanation of the system's functional and non-functional requirements and interfaces. It describes the features and capabilities SenseAI will provide, outlines system design constraints, assumptions, and dependencies to guide development.

This SRS is separated into different sections to increase readability, these sections include:

**Overall description (Section 2)**

A section for general description of the product and product perspective.

**Specific Requirements (Section 3)**

A section for describing both functional and non-functional requirements, design constraints, and software interfaces.

**References (Section 4)**

The section containing the articles in which we determined our requirements and the documents that helped us create our report.

2 Overall description
=====================

2.1 Product perspective
-----------------------

This project aims to develop a multi-modal psychology chatbot that analyzes users' emotional states and contexts and helps people with a psychological guideline. This chatbot will perform emotional analysis using text input, biometric data obtained from voice, facial expressions and wearable devices (e.g. smart watches) and provide personalized feedback. Users can use this application when they need instant support, check their old data and perform emotional state analysis. The application can be authenticated with the authentication API.Users' previous conversations will be deleted after a certain period of time in the database which can be set by either the users or the system.

### 2.1.1 System interfaces

The system will incorporate various interfaces, each designed to handle specific functionalities essential for the application's operation. These interfaces will process different types of user inputs, facilitate communication with external systems, and manage data effectively. Below are the system interfaces included in the system:

**User Interface:** The interface through which users interact with the chatbot. This interface receives input from the user, such as voice, facial expressions, biometric data, and text input.

**Voice Recognition Interface:** Analyzes the user's voice commands and emotional tone.

**Image Processing Interface:** A system interface that analyzes the user's facial expressions.

**Biometric Data Interface:** An interface that analyzes biometric data collected from the user's wearable devices (e.g., smartwatches).

**API Interfaces:** An interface that analyzes both historical and real time data from the user and provides instant feedback and suggestions by enabling the chatbot to integrate with external services (emotion analysis, biometric data collection, etc.). It is required for the client and server to communicate, allowing real-time data exchange and feedback. It ensures that requests sent by the client (user's device) are properly handled and processed by the server, which then returns appropriate responses to enrich the user experience.

### 2.1.2 User  interfaces

● The interfaces in the system should be designed to be user-friendly, guiding and easy to use.

● The login screen should be large enough to enter the username and password and should be adaptable to different screens. There should be no elements that will make it difficult for the user to click on a field or impair the readability of the interface.

● The buttons that the user will click on to select the desired data type on the homepage should be large enough and the fonts should be readable.

● The home screen should provide users with easy access to the new chat, previous chats and the user page.

● The menu structure should be intuitive so that users can easily access the information they need. The main menu should provide users with quick access to the desired section.

● Warning messages should provide clear and direct information to the user.

● The interface should allow users to perform functions quickly and effectively.

● The steps required for any operation should be minimized. Unnecessary complexity should be avoided and a user should be able to easily use this application with an average of 5 minutes of training.

● The interfaces should be designed in a way that the user can easily remember how to use the application.

● The application shall provide support for Dark Mode on both Android and iOS platforms. Dark Mode should be available as an optional interface theme for users who prefer a darker, more visually comfortable interface. This feature will automatically respect the device's system-wide theme settings (if enabled) and allow the user to toggle between Light and Dark modes from within the app settings.

● The application shall ensure that the user interface (UI) remains consistent and responsive (e.g. enabling screen rotation) across different screen sizes, resolutions, and platforms (Android and iOS). The design will be adaptive, ensuring that the app provides an optimal and consistent user experience regardless of whether the user is on a phone, tablet, or other device.[[1]](file:///C:/Users/E/Downloads/SRS_SenseAI_2.docx#_msocom_1) [[2]](file:///C:/Users/E/Downloads/SRS_SenseAI_2.docx#_msocom_2) 

### 2.1.3 Hardware  interfaces

The system will interact with several hardware components (cameras, microphones, biometric sensors, etc.) to collect data necessary for emotional analysis. The interfaces between the system (application) and these hardware components will be defined as follows:

1.  **Camera Interface (for Facial Expression Analysis)**

○ **Functionality:** Captures users' facial expressions for emotion detection.

○ **Connection:** Uses the Android **Camera2 API** to access the camera hardware and process image data. The app will interface with image-processing libraries like OpenCV to analyze facial expressions.

○ **Interaction:** The system will request camera permissions from the user and activate the camera only with the user's consent.

1.  **Microphone Interface (for Voice Emotion Detection)**

○ **Functionality:** Captures voice input for analyzing emotional tone and speech commands.

○ **Connection:** Utilizes Android's **AudioRecord** class or **MediaRecorder API** to access microphone data. The app will process the recorded audio using speech-to-text or emotion detection algorithms.

○ **Interaction:** The microphone will be activated only upon user permission, respecting privacy.

1.  **Biometric Sensor Interface (for Wearable Device Data)**

○ **Functionality:** Collects biometric data such as heart rate and stress levels from wearable devices (e.g., smartwatches).

○ **Connection:** Communicates with wearable devices via Bluetooth or wireless protocols using **Google Fit API** or third-party SDKs like **Samsung Health SDK** to retrieve data.

○ **Interaction:** Data will be fetched from the wearable device, with user consent for access to health-related data.

### 2.1.4 Software  interfaces

**Operating System (OS):** The application is built using the Flutter framework and relies on Android and iOS as the primary operating systems. The minimum required versions are Android 10 (API level 29) for Android devices and iOS 13.0 for iOS devices. These versions ensure that the application can access modern system APIs needed for biometric data, voice recognition, image processing, and other critical features. These OS versions also support improved privacy controls, security enhancements, and compatibility with Flutter plugins necessary for device functionalities.

**User Interface:** This is the interface where users interact with the chatbot. This interface receives various inputs from the user, such as voice, facial expressions, biometric data, and text input. It will be developed to have a user-friendly design, so that users can easily communicate with the chatbot.

**Voice Recognition Interface:** This is an interface that analyzes the user's voice commands and emotional tone. This interface ensures that voice commands are correctly perceived and that user emotions are extracted from the tone of voice. Real-time processing of the user's voice is a critical component for instant responses.

**Image Processing Interface:** This is a system interface that analyzes the user's facial expressions. This interface processes the necessary image data to determine the user's emotional state using face recognition and emotion analysis technologies. Real-time face recognition and emotion detection play an important role in the chatbot providing personalized feedback to the user.

**Biometric Data Interface(Google Fit):** An interface that analyzes biometric data received from wearable devices (e.g. smartwatches). This interface collects and interprets information such as heart rate, stress levels, and other health data. Integration of biometric data allows for more accurate feedback by providing a deeper understanding of the user's emotional state.

**Database Interface:** An interface where user data is stored and queried. This interface securely stores users' past sentiments, interactions, and other important information, and provides quick access when needed. The database interface is critical for managing and analyzing user data.[[3]](file:///C:/Users/E/Downloads/SRS_SenseAI_2.docx#_msocom_3) [[4]](file:///C:/Users/E/Downloads/SRS_SenseAI_2.docx#_msocom_4) 

### 2.1.5 Communication interfaces

The system will use secure and efficient methods for communication between its components. Firebase will handle real-time data updates and ensure everything is synced quickly across devices. Google Authentication API will securely handle user sign-ins and Google Fit API will help capture biometric data like heart rate. The system will also use RESTful APIs to make connecting the app to the backend simple and scalable.

The device should have access to a stable internet connection, Wi-Fi, or mobile data, to use all the functionalities.

### 2.1.6 Memory  constraints

● The SenseAI app should require a minimum of 2 GB of RAM for optimal performance.

● Facial recognition and speech-to-text functionality require real-time processing, which can consume significant memory resources. While modern mobile devices have 4 GB or more of RAM, setting 2 GB as the minimum ensures compatibility with a broad range of devices.

● Users might run the app alongside other applications. Allocating enough memory ensures smooth operation without crashes or significant lag.

● The app should require approximately 100 MB of available storage space for installation and operation.

● Previous queries will be kept in the database and will not be deleted unless the user is deleted. It will be used to analyze the query before and after.

### 2.1.7 Operations

#### **Regular Users:**

1. **Registration and Login:**

-   Users can register and log in to the system.
-   The system supports user authentication via an external authentication API to secure user accounts.

2. **Data Input and Interaction:**

-   Users can choose what type of query to send (text, image, audio, and biometric data).
-   Users can start new queries at any time.
-   Users can choose the type of query to send before initiating the emotional analysis process.

3. **Profile and Data Management:**

-   Users can update the data they entered during registration.
-   Users can update their mood in the profile section.
-   Users can access and delete previous chats.
-   Users can search for previous queries by the name generated by the AI or change the query name.

4. **Error Handling and Feedback:**

-   The system will handle errors such as data format issues or network connectivity problems.
-   Users will be notified if they exceed the character limit for text inputs or try to upload unsupported files.

5. **Emotional Analysis and Feedback:**

-   The system will analyze and process multiple types of inputs (biometric, audio, image) and provide real-time emotional feedback.
-   Users can view historical emotional feedback and insights from past chats. *(Clarification: Users do not perform emotional analysis; they receive system-generated insights.)*

6. **Multilingual Support:**

-   The system will offer multilingual support in future versions, starting with English as the primary language.

7. **Data Privacy:**

-   The application will manage user data in compliance with privacy laws, ensuring secure storage and processing of sensitive information.

8. **Query History and Last Access:**

-   Users can view the last query they interacted with and see the last query's access time and title.

#### **Administration:**

1. **User Management:**

-   Admins can manage user accounts, including registration approval, deactivation, or deletion.

2. **Access to All Data:**

-   Admins can access all users' historical data, chats, and other sensitive information (compliant with privacy laws).

3. **System Monitoring and Management:**

-   Admins can monitor the system's health, including server status, query load, and real-time user activity.

4. **Error and Issue Handling:**

-   Admins can investigate and resolve any system issues or bugs, providing system-level troubleshooting.

5. **Data Privacy and Compliance:**

-   Admins are responsible for ensuring that user data is securely stored and managed according to privacy regulations.

6. **System Maintenance:**

-   Admins can back up and restore system data.
-   Admins can add or remove users, reset user passwords, and modify user credentials.
-   Admins can add new admin users or change admin credentials.

### 2.1.8 Site  adaptation  requirements

The application will be developed for both iOS and Android platforms, with Android as the primary target.

### ■ User Customization Requirements

1.  Theme Selection: Users can toggle between Light and Dark Mode.
2.  Profile Personalization: Users can update their name, picture
3.  Personalized Feedback: Tailored emotional feedback based on input type.
4.  Language Preference: Users can choose their preferred language.
5.  Input Mode Preference: Users select their preferred input (text, voice, image, biometric).
6.  Saved Query Names: Users can rename saved queries for easier tracking.

2.2 Product functions
---------------------

● The system will analyze the users' emotional state and provide real-time feedback.

● The system should comply with ethical standards while providing advice on mental health and should be sensitive to the needs of the users.[2][3]

● Users can log in to the system by registering.

● Users can send text, image, audio and biometric query.

● The user should be able to choose what type of data to send from the homepage.

● Users can start new query whenever they want and access and delete old query from the user page.

● With the user-friendly interface, the user's interface will be easy to learn and remember with the use of the application.

● Wearable devices or existing health applications will be used for biometric data integration.

● The application will perform emotional analysis through multi-modal inputs such as voice, facial expressions, and biometric data collected from wearable devices like smartwatches.

● The system will analyze user responses using quantifiable metrics, such as numerical or statistical analysis, to derive insights about the mental state of the user. These insights will not be shared directly with the user but will inform the system's logic to provide personalized and contextually relevant responses back to the user.[[1]](file:///C:/Users/E/Downloads/SRS_SenseAI_2.docx#_msocom_1) 

2.3 User characteristics
------------------------

The intended users of SenseAI are primarily individuals seeking therapeutic assistance through a digital platform. Users are expected to have a general understanding of using mobile applications. No specific educational background is required; however, the app will be designed to cater to users with diverse educational levels, from high school students to professionals.

Given the nature of SenseAI as a mental support app using AI, users may have varying levels of comfort with AI interactions. Some users may feel hesitant or cautious about AI's ability to understand emotional context. Consequently, the app will prioritize transparent communication about data handling, privacy, and the limitations of AI responses to build user trust and enhance user comfort.

The administrators of SenseAI are responsible for managing the system, user data, and ensuring privacy and security. They should have basic technical skills and an understanding of data privacy regulations. Administrators must be comfortable with managing user accounts, moderating content, and ensuring the proper functioning of the AI. Their role also involves transparent data handling to build user trust and ensure a secure environment.

2.4 Constraints
---------------

**Hardware Constraints (HW)**

● 5 users supported simultaneously in the first stage: The system will support up to 5 concurrent users in the initial phase, and this number can be scaled as the hardware capacity improves.

● App size under 150 MB: The total size of the application should not exceed 150 MB to ensure it can be efficiently installed and run on various devices.

**Software Constraints (SW)**

● Text input character limit: The application will enforce a character limit on text inputs, with the exact limit determined during development. A warning will be shown for users who exceed the character limit.

● Video size and image resolution limits: The size and resolution of videos and images that users send will have specific limits, to be defined by the development team. Unsupported formats or sizes will trigger a warning message.

● 95% response time under 1 minute: The system is expected to process and return 95% of the responses to users within 1 minute.

● Previous query titles cannot exceed 100 characters: Users will not be able to set query titles exceeding 100 characters when renaming them.

**Operating System Constraints (OS)**

● Data privacy and compliance: User data must be stored and processed in compliance with data privacy laws, including the regulations specified for the target OS (e.g., Android and iOS).

**User Constraints**

● Data storage duration for previous chats: Users' previous AI chats will be stored in the database for a period to be determined by the development team, and users will be informed about this period.

● Unsupported features warning for users: Users who try to upload unsupported data (e.g., large video files or exceeding text input limits) will receive an appropriate warning message.

2.5 Assumptions and dependencies
--------------------------------

● **User permissions**: Permissions such as camera and microphone access are assumed to be allowed by the user.

● **User Device Specifications: **The characteristics of the devices that users use to access the software can affect the performance of the application. For example, optimization requirements may arise for devices with lower hardware specifications. The mobile devices are assumed to have working camera microphone and touch screen. Also users are assumed to be familiar with basic smart device interactions.

● **Network Conditions: **Users' internet connection speeds and network conditions can affect the performance of the software. Conditions such as longer response times or data loss for low-bandwidth connections may require reconsideration of the requirements.

● **Audio and Visual Quality: **The audio and video quality delivered to users can significantly impact the user experience. Inadequate audio or video quality can make communication difficult to understand and can reduce the effectiveness of the application. Therefore, the requirements should be updated to ensure high-quality audio and video streaming.

2.6 Apportioning  of  requirements
----------------------------------

● **Additional Emotion Recognition Modes: **Additional emotion recognition modes (e.g. stress management or relaxation techniques) added to better understand the user's mood.

● **More Integration Options: **A wider range of integrations with different wearable devices. For example, connection with more brands and models of smartwatches or fitness trackers.

● **Enhanced UI Features: **Added more customization options in the UI design to enhance the user experience.

3  Specific Requirements
=======================

3.1   External  Interface Requirements
--------------------------------------

### 3.1.1 User interfaces

This section will describe the logical characteristics of each interface in the system. The section will include wireframes to better describe the interface.

#### ● 3.1.1.1 Sign Up

On the Sign Up page, users will register to the system with an e-mail address and a password they will specify. E-mail and password are mandatory fields on this page. With "Google" sign users can login with their google account. Users must click the "Sign Up" button to complete their registration to the system. (Figure 2)

#### ● 3.1.1.2 Login/Sign In

The Login page is for users to access the system through their existing accounts. The required fields for this page are e-mail and password. With "Google" sign users can login with their google account. After the fields are provided, users can click the "Log In" button to access the system. With "Remember Me" button users can access their account without sign in process. (Figure 1)

#### ● 3.1.1.3 Chat History

In this interface, users can access, delete and update their previous queries. Each query is kept with its date and title. Users can search for old queries with the search icon. They can add new queries with the "+" button. (Figure 5)

#### ● 3.1.1.4 Profile

Users can update their mood in the profile section, see the last query access time and the title of the last query they talked about. They can start a new query with the "Start conversation" button. They can also access the settings page, chat section and profile page via the corresponding buttons. (Figure 6)

#### ● 3.1.1.5 Settings

On this page, users can go to account settings, share the application URL, manage notifications, access privacy policy, terms & conditions and log out. They can go back to the previous page with the button on the top left. Users can access the chat section and profile page with the buttons below.  (Figure 9)

#### ● 3.1.1.6 Admin

When the admin clicks on the "Review User Record" button, they can search for a user by ID or Username with the search button in the window that opens. Users are listed according to the search. The admin selects the user to see the record. They can see ID, username, e-mail, last access date, query contents and log in/log out activities. They can see the queries of the users with the "query contents" button, the "log in/log activity history screen opens. They select a user for controlling from the list that appears. Admin can make the user an admin, block them or manage access. Admin can go to the settings page with the button on the top right. (Figure 7)

#### ● 3.1.1.7 Home Page

Users can go to the previous query page with the "Chat history" button, write their own thoughts in the "My Inbox" section, access the settings page with the icon at the top left, and access the chat section and profile page with the buttons at the bottom. (Figure 3)

#### ● 3.1.1.8 Chat Page

On this page, users send queries to the system and receive answers. Users can select the query type they will send with the paperclip icon at the top, and switch to dark mode with the icon next to it. They can go to the previous page. (Figure 4)

#### ● 3.1.1.9 Forgot Password

If the user clicks on the "forgot password" button, the system directs them to a page where they will write the e-mail that will reset the password. If they enter a valid e-mail, the user should be directed to the page where they will determine the new password. They should click on the "Submit Password" button to save the new password. (Figure 8)

* Login_01 ![Login_01](https://github.com/user-attachments/assets/fcce1b60-161a-438a-b288-295b898404b8) 
* Login_02 ![Login_02](https://github.com/user-attachments/assets/96ae09e4-983a-40e7-81e3-3bfb47deef6c)
* Login_03 ![Login_03](https://github.com/user-attachments/assets/738858d2-e590-44d7-bc1b-1097813a9539)
* Login_04 ![Login_04](https://github.com/user-attachments/assets/3a167ae2-b4d6-4ae9-9862-f6db3954124c)
* Main_01 ![Main_01](https://github.com/user-attachments/assets/17c859b0-04c2-4594-9207-acca1d992874)
* Main_02 ![Main_02](https://github.com/user-attachments/assets/ce4207c5-7bf0-4cf9-a48e-eb40ee70235b)
* Profile_01 ![Profile_01](https://github.com/user-attachments/assets/7a696463-b627-4327-9a45-408e51359d3e)
* Chat_01 ![Chat_01](https://github.com/user-attachments/assets/4e9ed242-e7c9-4c4f-9fb1-fcfb3b3f3ff2)
* Chat_02 ![Chat_02](https://github.com/user-attachments/assets/dd5c3265-7c0a-4400-a32c-f63cfa29a742)
* Admin_01 ![Admin_01](https://github.com/user-attachments/assets/05f35d32-7611-4290-b735-cb11b8ede3cd)
* Admin_02 ![Admin_02](https://github.com/user-attachments/assets/265b0472-4cc5-4709-b50b-1c67f2d84d15)
* Admin_03 ![Admin_03](https://github.com/user-attachments/assets/5de77566-06b0-438c-a774-3aca22cb9078)
* Admin_04_05_06 ![Admin_04_05_06](https://github.com/user-attachments/assets/3749e644-862c-4977-8450-591d866dd17e)
 

### 3.1.2 Hardware interfaces

#### ● 3.1.2.1 Input Devices

* Touchscreen: SenseAI should support touch input on the mobile device’s touchscreen for user interactions such as tapping and swiping.
* Microphone:
 The devices that users use should support microphone input for inputs sent via voice.
* Camera: Camera should be supported for inputs received from users’ facial expressions.
* Sensor: Smartwatch input should be supported for inputs received from users’ watches.

#### ● 3.1.2.2 Output Devices

* Display: SenseAI should be able to render the user interface on the mobile device's screen, utilizing the available screen resolution and aspect ratio.

#### ● 3.1.2.3 Network Connectivity

SenseAI will require access to the device's internet connection to communicate with external services.

### 3.1.3 Software interfaces

Software Interfaces will have the features mentioned in the 2.1.4 Software Interfaces section.

### 3.1.4 Communications interfaces

Communication Interface will have the features mentioned in the 2.1.5 Communication Interfaces section.



3.2   Functional Requirements
--------------------------------------

In this section, the functional requirements for the SenseAI project will be defined by the system features and the main services provided by the product. Below is the requirement list and use case diagram showing the users and their operations at a high level.


**Users**
_User Functional Requirements (User-FR)_

* User-FR-01: The system shall allow users to register and log in to the application.
* User-FR-02: Users shall be able to update and delete the information entered during registration.
* User-FR-03: The system shall enable users to send data via text, images, audio, and biometric data.
* User-FR-04: Users shall be able to choose the type of query (text, image, audio, or biometric data) from the homepage.
* User-FR-05: Users shall be able to start new AI chats and access or delete old chats from their history page.
* User-FR-06: Users shall be able to search past queries by title and change the query name from history.
* User-FR-07: Users shall be able to choose between dark mode and light mode.
* User-FR-08: Users shall be able to subscribe to premium features or make in-app purchases for advanced functionalities.
* User-FR-09: Users shall be guided by the system to ensure images are taken in sufficient lighting and at appropriate angles for accurate analysis.
* User-FR-10: The system shall warn users when videos/photos exceed the size limit or when texts exceed the character limit.

**Administrators**
_Admin Functional Requirements (Admin-FR)_

* Admin-FR-01: Administrators shall be able to monitor the system's compliance with ethical standards.
* Admin-FR-02: Administrators shall manage premium feature access and subscription statuses for users.
* Admin-FR-03: Administrators shall be able to track data quality issues and provide resolution guidelines to users.
* Admin-FR-04: Administrators shall oversee system updates to support additional languages and ensure accurate localization.

**System**
_System Functional Requirements (System-FR)_

* System-FR-01: The system shall analyze the user’s emotional state and provide feedback.
* System-FR-02: The system shall comply with ethical standards when providing mental health advice, ensuring sensitivity to users' needs.
* System-FR-03: Wearable devices or existing health applications shall be integrated for biometric data.
* System-FR-04: The system shall provide a user-friendly interface that is easy to learn, remember, and visually appealing.
* System-FR-05: The system shall clearly convey problems to users when errors occur and allow recovery.
* System-FR-06: The system shall support user authentication via an external authentication API to secure access to personal data and interactions.
* System-FR-07: The system shall initially support the English language, with future multilingual expansion potential.

_**Non-Functional Requirements (NFR)**_

* NFR-01: The system shall ensure high performance, with minimal response time for user queries.
* NFR-02: The system shall adhere to security standards to protect user data and privacy.
* NFR-03: The interface shall maintain visual consistency and responsiveness across multiple devices.
* NFR-04: The system shall be scalable to handle increased user traffic and data volume in the future.
* NFR-05: The system shall log errors and system performance metrics for analysis and troubleshooting.
* NFR-06: The system shall maintain a 99.9% uptime reliability rate.
* NFR-07: The application shall comply with applicable data protection regulations (e.g., GDPR, HIPAA).

Func_Req ![Func_Req](https://github.com/user-attachments/assets/f52138d9-208a-46dc-a98f-89f4a00a07fa)


### 3.2.1 SenseAI users

#### ● 3.2.1.1 Logging in

##### ● 3.2.1.1.1 Introduction/Purpose of feature

The Logging In feature allows authorized users to securely access the SenseAI application and their personalized data. This feature serves as an entry point to ensure data privacy, personalized experience, and user accountability. The system should let users stay logged in once login is successfully completed.

##### ● 3.2.1.1.2 Stimulus/Response sequence

1. System: Check if user logged in before
2. System: Direct to landing page if user logged in
3. System: Else, show login screen with text fields for e-mail and password
4. User: Fills in account info 
5. User: Tap login
6. System: Check account credentials and direct user to landing page if correct
7. System: Else show error

##### ● 3.2.1.1.3 Associated functional requirements

**REQ-001: User Authentication via Google**
* Users should be able to log in using their Google accounts.

**REQ-002: User Sign-Up with Email and Password**
* Users should be able to sign up by inputting their email and a password.

**REQ-003: User Logout Functionality**
* Users should be able to log out of their account at any time.

**REQ-004: Persistent Login State**
* Logged-in users should remain logged in unless they explicitly log out. Closing the app should not log them out. The login screen should be bypassed for users who are already logged in.

Activity_Diagram 
![Act_Diagram](https://github.com/user-attachments/assets/caa3c177-8091-4502-9272-a8b1a1e99b0a)


#### ● 3.2.1.2 Forgot password

##### ● 3.2.1.2.1 Introduction/Purpose of feature

The system shall allow users to securely update their passwords to maintain account security and protect their personal information. This feature ensures that users can regularly update their credentials or recover access in case of a potential breach.

##### ● 3.2.1.2.2 Stimulus/Response sequence

1. System: Display a "Change Password" option in the account settings.
2. User: Taps on the "Change Password" option.
3. System: Prompt the user to input their current password and the new password twice for confirmation.
4. User: Enters the current password and the new password.
5. System: Validates the current password and checks if the new password meets the required security criteria (e.g., length, character mix).
6. System: If validation passes, update the password and confirm the change to the user.
7. System: If validation fails, display an error message and prompt the user to try again.

##### ● 3.2.1.2.3 Associated functional requirements

**REQ-005: Verify Current Password Before Update**
* The system must verify the user’s current password before allowing the password to be updated.

**REQ-006: New Password Security Standards**
* The new password must meet defined security standards, including a minimum length, inclusion of special characters, and exclusion of easily guessable patterns.

**REQ-007: Confirmation on Password Change**
* The system should send a confirmation email or notification upon successful password change.

**REQ-008: Block Repeated Passwords**
* The feature must block the repeated use of the last X passwords for additional security.

**REQ-009: Account Lock After Multiple Failed Attempts**
* If the password change attempt fails multiple times, the system must temporarily lock the account to prevent unauthorized access.

#### ● 3.2.1.3 Sign up

##### ● 3.2.1.3.1 Introduction/Purpose of feature

The system shall provide new users with a secure and user-friendly way to create an account. This feature ensures the onboarding process is seamless while verifying the user's identity and maintaining system integrity.

##### ● 3.2.1.3.2 Stimulus/Response sequence

1. System: Display a "Sign Up" form with fields for required information (e.g., email, password, name).
2. User: Fills out the required information and submits the form.
3. System: Validate the input data for accuracy and completeness (e.g., valid email format, strong password).
4. System: Check if the email is already associated with an existing account.
5. System: If validation passes, create a new user account and send a confirmation email or message to the provided address.
6. System: If validation fails, display an error message and prompt the user to correct the input.

##### ● 3.2.1.3.3 Associated functional requirements

**REQ-010: Ensure Unique Email Addresses**
* The system must ensure that email addresses are unique and not already in use.

**REQ-011: Password Security Criteria**
* Passwords must meet security criteria, including minimum length, inclusion of special characters, and resistance to dictionary attacks.

**REQ-012: Email Verification**
* The system should require users to verify their email address by sending a confirmation link or code.

**REQ-013: Encryption of Sensitive User Data**
* The system must encrypt sensitive user data, such as passwords, during storage and transmission.

**REQ-014: User Input Error Messages**
* The system should provide error messages that guide users in correcting any issues with their input (e.g., “Email already in use” or “Password is too weak”).

**REQ-015: Compliance with Data Privacy Regulations**
* The feature must comply with data privacy regulations by securely handling user-provided information.

**REQ-016: Optional Profile Fields**
* Optional fields for user profile information (e.g., phone number, date of birth) should be clearly marked and not mandatory for account creation.

#### ● 3.2.1.4 Sending text for analysis

##### ● 3.2.1.4.1 Introduction/Purpose of feature

The system shall allow users to input text for emotion and sentiment analysis, enabling SenseAI to interpret emotional cues within user responses. By processing the input, SenseAI’s analysis module will detect underlying emotions (e.g., happiness, sadness, anger) and overall sentiment (positive, negative, neutral).

##### ● 3.2.1.4.2 Stimulus/Response sequence

1. System: Show textbox for input
2. User: Enter input. 
3. User: Taps "Send" button.
4. System: Validates text input and sends it to the model for analysis with other input types (if exists).
5. System: Displays loading indicator.
6. Model: Processes the input.
7. System: Receives analysis results, saves it to the database and the device.
8. System: Displays results to the user.

##### ● 3.2.1.4.3 Associated functional requirements

**REQ-017: Chat Interface Appearance**
* Chatting with the AI should look and feel like users are chatting with a friend on an app. Both input and output text should be displayed as text bubbles, and the screen should be vertically scrollable.

**REQ-018: Keyboard Interaction**
* The device's keyboard should not obstruct previous text while the user is typing new inputs.

#### ● 3.2.1.5 Using voice as input

##### ● 3.2.1.5.1 Introduction/Purpose of feature

The system shall allow users to input audio by processing the audio through text-to-speech conversion. It shall also take audio input and analyze it to return a response to the user.

##### ● 3.2.1.5.2 Stimulus/Response sequence

1. System: Show microphone icon for input
2. User: Taps the icon
3. User:Speaks to the microphone.
4. System: Detects speech and uses TTS (text to speech) and converts it to text input.
5. System: Validates input and sends it to the model for analysis with other input types (if exists).
6. System: Displays loading indicator.
7. Model: Processes the input.
8. System: Receives analysis results, saves it to the database and the device.
9. System: Displays results to the user.


##### ● 3.2.1.5.3 Associated functional requirements

**REQ-019: Display User Input in Textbox**
* The transcript of the user’s input should be added to the input textbox, ready to be sent.

#### ● 3.2.1.6 Sending image for analysis

##### ● 3.2.1.6.1 Introduction/Purpose of feature

The system shall allow users to input photos using their smart devices for analysis, enabling SenseAI to process the images and extract actionable insights, such as object recognition, emotional tone assessment, or visual patterns, to enhance the overall analysis process.

##### ● 3.2.1.6.2 Stimulus/Response sequence

1. System: Show image icon for input
2. User: Taps the icon.
3. System: Enables the front camera for taking a photo
4. User: Takes a photo.
5. System: Validates input and sends it to the model for analysis with other input types (if exists).
6. System: Displays loading indicator.
7. Model: Processes the input.
8. System: Receives analysis results, saves it to the database and the device.
9. System: Displays results to the user.


##### ● 3.2.1.6.3 Associated functional requirements

**REQ-020: In-App Photo Capture**
* Users should be able to take photos without exiting the app.

#### ● 3.2.1.7 Sending heartbeat info for analysis

##### ● 3.2.1.7.1 Introduction/Purpose of feature

The system shall enable SenseAI to receive and analyze users' heartbeat information to assess emotional or physical states. This analysis will take into account the user’s age, as age-related differences can impact heart rate norms and interpretations. By factoring in age, SenseAI can more accurately identify deviations from typical heartbeat patterns, helping to gauge stress, anxiety, or relaxation levels.

##### ● 3.2.1.7.2 Stimulus/Response sequence

1. System: Display option for biometric data input.
2. User: Either check or uncheck the option
3. System: Check if the user has checked or unchecked the option for biometric data input. If checked, proceed; if unchecked, skip the biometric data retrieval step.
4. System: Check if Google Fit API is successfully connected to the user’s account (is the user authenticated on Google Fit?).
5. System: Check if the required biometric data (BPM) is available in Google Fit. If data is unavailable or incomplete, prompt the user to provide manual input or skip this step.
6. System: Access today’s google fit information(BPM) of the user and send it to the model along with other input type (if exists)
7. System: Displays loading indicator.
8. Model: Processes the input.
9. System: Receives analysis results, saves it to the database and the device.
10. System: Displays results to the user.

##### ● 3.2.1.7.3 Associated functional requirements

**REQ-021: Access Latest Heartbeat Data**
* The system should be able to access the latest heartbeat information from the user’s Google Fit account.

**REQ-022: Google Fit Account Linking**
* Users should only be able to use this input option if they have a Google Fit account linked. If no account is linked, the option should be grayed out, and tapping it should show a text bubble informing users to link their Google Fit accounts.

**REQ-023: Error Handling for Data Retrieval**
* If an error occurs while retrieving information or if no data exists, the app should inform the user about the error.

#### ● 3.2.1.8 Viewing previous analysis (history)

##### ● 3.2.1.8.1 Introduction/Purpose of feature

The system shall provide users with access to a history feature, allowing them to view previous analyses and insights generated by SenseAI. This history will include past sentiment, emotion analyses from text, heartbeat, and image inputs, enabling users to track trends and changes over time. By offering a historical view, SenseAI aims to support users in understanding their emotional patterns and progress

##### ● 3.2.1.8.2 Stimulus/Response sequence

1. System: Display option to view past analysis results
2. User: Selects the option to view previous analysis.
3. System: Checks if the user has any stored analysis results in the database or device.
4. If results are found, proceed.
5. If no results are found, display a message such as "No previous analysis available.”
6. System: Retrieves and displays a list of previous analysis results.
7. User: Selects a specific past analysis entry to view detailed results.
8. System: Displays the selected analysis details, including insights, graphs, and any other relevant data.
9. User: Optionally, chooses to delete or update past analysis results (if allowed by the system).
10. System: If the user deletes or updates, confirms action and updates the database accordingly.
11. System: displays the updated history of deletion.

##### ● 3.2.1.8.3 Associated functional requirements

**REQ-024: Display Interaction History with Dates**
* The history of previous interactions should be displayed with dates.

**REQ-025: Chronological Order of History**
* Users should be able to view the history in chronological order.

**REQ-026: Delete Previous Interactions**
* Users should be able to delete previous conversations.

**REQ-027: Search and Filter History**
* The system should provide a search or filter option, allowing users to find specific past interactions based on keywords or date ranges.

Activity_Diagram_For_Sending_Input ![Act_Diagram_Sending_Inp](https://github.com/user-attachments/assets/47bc8271-6310-4486-927f-35b8c079ba7f)


### 3.2.2 Admin

#### ● 3.2.2.1 Logging in

The Logging In feature allows admins to securely access the SenseAI application and their personalized data. This feature serves as an entry point to ensure data privacy, personalized experience, and user accountability. The system should let users stay logged in once login is successfully completed.

##### ● 3.2.2.1.1 Stimulus/Response sequence

1. System: Check if user logged in before
2. System: Direct to landing page if user logged in
3. System: Else, show login screen with text fields for email and password
4. User: Fills in account info 
5. User: Tap login
6. System: Check account credentials and direct user to landing page if the user is admin
7. System: Else show error

##### ● 3.2.2.1.2 Associated functional requirements

**REQ-001: Secure Admin Authentication**
* The system must securely authenticate the admin's credentials using industry-standard encryption methods.

**REQ-002: Session Token Management**
* The system should store a secure session token to keep the admin logged in until the session expires or the admin logs out manually.

**REQ-003: Skip Login for Active Sessions**
* If the user has previously logged in and their session is active, the system should skip the login screen and redirect them directly to the landing page.

**REQ-004: Error Messages for Invalid Login**
* Invalid login attempts should trigger appropriate error messages (e.g., "Invalid email or password") without exposing sensitive information.

**REQ-005: Retry Limit and Lockout**
* The system must enforce a retry limit to prevent brute-force login attempts and temporarily lock the account after exceeding the limit.

**REQ-006: Admin Role Validation**
* The login feature must validate that the user has an admin role before granting access to the admin dashboard or personalized data.

**REQ-007: Forgot Password Option**
* A "Forgot Password" option should be available to help admins recover access in case of credential loss.

#### ● 3.2.2.2 Forgot password

##### ● 3.2.2.2.1 Introduction/Purpose of feature
 
The system shall allow users to securely update their passwords to maintain account security and protect their personal information. This feature ensures that users can regularly update their credentials or recover access in case of a potential breach.

##### ● 3.2.2.2.2 Stimulus/Response sequence

1. System: Display a "Change Password" option in the account settings.
2. User: Taps on the "Change Password" option.
3. System: Prompt the user to input their current password and the new password twice for confirmation.
4. User: Enters the current password and the new password.
5. System: Validates the current password and checks if the new password meets the required security criteria (e.g., length, character mix).
6. System: If validation passes, update the password and confirm the change to the user.
7. System: If validation fails, display an error message and prompt the user to try again.

##### ● 3.2.2.2.3 Associated functional requirements

**REQ-008: Password Change Verification**
* The system must verify the user’s current password before allowing the password to be updated.

**REQ-009: Password Security Standards**
* The new password must meet defined security standards, including minimum length, inclusion of special characters, and exclusion of easily guessable patterns.

**REQ-010: Confirmation Notification**
* The system should send a confirmation email or notification upon successful password change.

**REQ-011: Password Reuse Prevention**
* The feature must block repeated use of the last X passwords for additional security.

**REQ-012: Account Lock on Multiple Failed Attempts**
* If the password change attempt fails multiple times, the system must temporarily lock the account to prevent unauthorized access.

#### ● 3.2.2.3 Sign up

##### ● 3.2.2.3.1 Introduction/Purpose of feature
 
The system shall provide new users with a secure and user-friendly way to create an account. This feature ensures the onboarding process is seamless while verifying the user's identity and maintaining system integrity.

##### ● 3.2.2.3.2 Stimulus/Response sequence

1. System: Display a "Sign Up" form with fields for required information (e.g., email, password, name).
2. User: Fills out the required information and submits the form.
3. System: Validate the input data for accuracy and completeness (e.g., valid email format, strong password).
4. System: Check if the email is already associated with an existing account.
5. System: If validation passes, create a new user account and send a confirmation email or message to the provided address.
6. System: If validation fails, display an error message and prompt the user to correct the input.

##### ● 3.2.2.3.3 Associated functional requirements

**REQ-013: Unique Email Validation**
* The system must ensure that email addresses are unique and not already in use.

**REQ-014: Secure Password Criteria**
* Passwords must meet security criteria, including minimum length, inclusion of special characters, and resistance to dictionary attacks.

**REQ-015: Email Verification**
* The system should require users to verify their email address by sending a confirmation link or code.

**REQ-016: Encryption of Sensitive Data**
* The system must encrypt sensitive user data, such as passwords, during storage and transmission.

**REQ-017: User Input Error Messages**
* The system should provide error messages that guide users in correcting any issues with their input (e.g., “Email already in use” or “Password is too weak”).

**REQ-018: Data Privacy Compliance**
* The feature must comply with data privacy regulations by securely handling user-provided information.

**REQ-019: Optional User Profile Fields**
* Optional fields for user profile information (e.g., phone number, date of birth) should be clearly marked and not mandatory for account creation.

#### ● 3.2.2.4 Review user record

##### ● 3.2.2.4.1 Introduction/Purpose of feature
 
This feature enables admins to access and manage detailed records of individual users, including their activities, queries, and biometric or manual inputs. It supports efficient monitoring and accountability while ensuring user data privacy and system transparency.

##### ● 3.2.2.4.2 Stimulus/Response sequence

1. System: Display a list of user records in the admin panel, with options to search and filter users.
2. Admin: Search for or filter the user list to locate a specific user ID,username and select the user record.
3. System: Retrieve and display the selected user's record with the following sections:
> Personal Information:
> > 1. Username, email address, user ID, account status (active/inactive).
> System Interaction Logs:
> > User’s login/logout actions, connection status.
> > The last active date and time on the application.
> Query History:
> > A chronological list of all queries submitted by the user:
> > *  Query content.
> > *  Submission date and time.
> > *  Results or error messages returned for the query.
> > *  Query status (completed, failed, pending).
> Biometric Data:
> > Latest biometric data (e.g., BPM) if the user is connected to Google Fit.
> > Connection status: "Connected" or "Not Connected."
> Linked Services:
> > Status of connections with external services like Google Fit.
4. System: Display a confirmation dialog for each selected action.
5. Admin: Confirm or cancel the action.
6. System: Execute the action, display a record.

##### ● 3.2.2.4.3 Associated functional requirements

**REQ-020: User Record Management**
* The system must provide an interface for searching, filtering, and viewing user records.

**REQ-021: Query History Display**
* The user's query history must be displayed in detail, including query content, results, timestamps, and statuses.

**REQ-022: Biometric Data Access**
* Biometric data should only be displayed if the user is connected to an external service like Google Fit.

**REQ-023: Admin Action Logging**
* All admin actions must be logged with action type, timestamp, and admin identity for auditing purposes.

**REQ-024: Authorized Admin Access**
* User details can only be edited or deleted by authorized admins.

**REQ-025: Query History Search and Filter**
* The query history must support search and filter functionality for efficient review.

**REQ-026: Separate Activity Logs**
* The system must maintain separate logs for user and admin activities.


#### ● 3.2.2.5 User access control

##### ● 3.2.2.5.1 Introduction/Purpose of feature
 
This feature allows admins to manage and regulate user access within the system. It enables the assignment of roles, permission settings, and account status management, ensuring that users can only access the resources and actions appropriate to their role. This is critical for maintaining security, privacy, and operational efficiency within the application.

##### ● 3.2.2.5.2 Stimulus/Response sequence

1. System: Search users with options to search, filter, and sort by roles, permissions, or activity status (active/inactive).
2. Admin: Select a specific user from the list to review or modify their access permissions.
3. System: Retrieve and display the selected user’s access details.
4. Admin: Closes an account, changes access permissions, or changes the role of another account.
5. System: Display a confirmation dialog summarizing the changes.
6. Admin: Confirm or cancel the action.
7. System: Execute the changes, update the user’s record in the database, and display a success or error message. 


##### ● 3.2.2.5.3 Associated functional requirements

**REQ-027: Unified Dashboard for User Access Management**
* The system must provide a unified dashboard for searching, filtering, and managing user access.

**REQ-028: Role and Permission Impact Preview**
* Changes to roles, permissions, or account statuses must show their impact clearly before confirmation.

**REQ-029: Admin Action Audit Log**
* The system must maintain an audit log of all actions performed, including timestamps, changes, and admin details.

**REQ-030: Safeguards for Account Status Changes**
* Account status changes should have safeguards (e.g., warnings) to prevent unintentional lockouts.

**REQ-031: Independent Management of Permissions and Roles**
* Permissions and roles should be manageable independently to ensure granular control over access.


3.3   Performance requirements
--------------------------------------

* The application shall be available 24/7 to ensure accessibility at any time.
* 95% of system responses to user requests shall be completed within 1 minute to ensure timely feedback.
* The system shall initially support up to 5 simultaneous users, with scalability to support more users as the application matures and a more advanced hardware is provided.
* The system shall handle multimodal data types, including text, images, audio, and biometric data.
* Users who engage with audio and video functionalities shall use compatible devices to ensure smooth data transmission and processing.

3.4   Logical database requirements
--------------------------------------

The system must ensure 24/7 availability of the database without any interruption or service interruption. The database will be backed up daily to ensure uninterrupted accessibility of the database in the event of hardware or software failure, to ensure data integrity and to support disaster recovery procedures. Users' past queries will be stored in the database indefinitely until the user deletes them.

3.5   Design constraints
--------------------------------------

The server's processor power, RAM and storage capacity should not negatively affect the performance of the Chatbot as the number of users increases. The device should support microphone, camera, smart watch, touchscreen features.

### 3.5.1 Standards compliance

#### 3.5.1.1 Material Design Guidelines

Sense AI’s user interface will be designed in accordance with Google’s Material Design Principles[4] to provide a consistent, modern, and user-friendly experience. Material Design provides a comprehensive guide to visual design, motion, and interaction principles that enhance usability and add aesthetic appeal. This design approach makes it easy for users to interact naturally with the chatbot, while providing a professional and reliable interface standard.

3.6   Software system attributes
--------------------------------------

### 3.6.1 Reliability

A chatbot system that provides psychological support is critical in terms of reliability. The system must provide a sustainable service without losing users' past conversations and analyses. Therefore, regular data backup mechanisms will be implemented. In addition, continuous tests will be conducted to minimize system errors and provide uninterrupted service.

### 3.6.2 Availability

The system should be available 24/7 and include recovery and restart mechanisms for disaster recovery situations. High availability (HA) infrastructure will be used to minimize user waiting time.

### 3.6.3 Security

Users’ personal data and chat content must be protected against both accidental and malicious access. Security measures will include:

* Use of reliable cryptographic algorithms (e.g. AES-256) [5]to encrypt data,
* Two-factor authentication for user logins,
* Role-based access control to ensure only authorized individuals can access sensitive data,
* Regular verification processes to ensure data integrity.

### 3.6.4 Maintainability

The chatbot will be developed in a modular structure. Each function will be in a separate module and these modules can be updated or changed independently when necessary. Thanks to the object-oriented design, it will be easy to expand the chatbot by adding new features or improving existing features. The system should allow automatic updates to be installed remotely via the Google Play Store and Apple App Store without requiring user intervention. Updates should not disrupt the user experience and should ensure the integrity and security of the data. The system will apply Over-the-Air (OTA) updates to keep the system up to date via the Google Play Store and Apple App Store.

### 3.6.5 Portability

The mobile application that offers psychological support will be developed in a way that it can work seamlessly on different mobile devices and operating systems (iOS, Android). In this direction:

* Platform-dependent codes will be minimized,
* Tools that provide cross-platform compatibility will be used in the development process,
* It will be optimized to meet the requirements of mobile application stores,
* Its compatibility with various screen sizes and resolutions will be tested.
* This approach will ensure that the application offers a seamless user experience on different devices.

4  References
=======================

1. Software Engineering Department, "Graduation Projects," SENG, [Online]. Available: https://seng.cankaya.edu.tr/graduation-projects/. [Accessed 28 June 2024].
2. American Psychiatric Association, Diagnostic and Statistical Manual of Mental Disorders, Fifth Edition (DSM-5). Arlington, VA: American Psychiatric Publishing, 2013.
3. American Psychological Association, Guidelines for the Practice of Telepsychology. [Online]. Available:[ https://www.apa.org/practice/guidelines/telepsychology](https://www.apa.org/practice/guidelines/telepsychology), 2013.
4. Google. (2024). Material Design Guidelines. Retrieved from https://material.io/design
5. NIST Special Publication 800-57 - Recommendation for Key Management: Part 1 (Current Practices).
