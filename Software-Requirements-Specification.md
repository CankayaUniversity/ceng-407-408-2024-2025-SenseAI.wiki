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
