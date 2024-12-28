## 1. Introduction

### 1.1 Purpose

The purpose of this Software Design Document (SDD) is to provide a comprehensive and detailed description of the architecture, design, and implementation approach for the SenseAI project. The SDD serves as a blueprint to ensure that all stakeholders have a clear understanding of the system’s structure, its components, and their interactions.

This document is intended for:

- **Development Team:** To implement the features and functionality outlined in the requirements.  
- **Project Stakeholders:** To review and validate the proposed design.  
- **Quality Assurance Team:** To understand the system design for testing purposes.  
- **End-User Representatives:** To provide feedback and confirm the application addresses their expectations.  
- **Project Managers:** To ensure the design aligns with project objectives.  
- **Future Developers/Maintainers:** To understand the original design and purpose for updates or maintenance.  

This document is designed to be accessible and useful for both technical and non-technical stakeholders.

### 1.2 Scope

This SDD outlines the design of the SenseAI system, which aims to facilitate mood tracking, data analysis, and session-based communication.

The document will cover:

- The overall system architecture.  
- Detailed descriptions of system components and their interactions.  
- Data models and storage mechanisms.  
- Interfaces and dependencies.  
- Non-functional requirements, such as performance and scalability.  

The SDD will not include:

- Detailed implementation code.  
- End-user documentation or training materials.  

The intended audience includes developers, testers, project managers, and stakeholders who are involved in the project lifecycle.

### 1.3 Definitions, acronyms, and abbreviations

| Term      | Description                          |
|-----------|--------------------------------------|
| AI Modal  | Artificial Intelligence Modal        |
| IOS       | iPhone Operating System             |
| IP        | Internet Protocol Address           |
| OS        | Operating System                    |
| RAM       | Random Access Memory                |
| SSD       | Solid State Disk                    |

### 1.4 References

- Software Design Description (SDD) IEEE 1016-2009, 2017. [Online]. Available: [SDD IEEE 1016-2009](https://cengproject.cankaya.edu.tr/wp-content/uploads/sites/10/2017/12/SDD-ieee-1016-2009.pdf). [Accessed: Dec. 27, 2024].

### 1.5 Overview

This document details the design and development process of a software or system. Below are summaries of the topics covered in each section:

- **Architecture (Section 2):** This section outlines the overall architecture of the system. It describes the architectural components, structures on the client and server sides, and how these components interact with each other. The main components of the system and their interconnections are detailed.  

- **User Interface (Section 3):** The user interface design is explained in this section. The design of different screens and the functionalities they provide are discussed. Interface components and the interaction methods used to improve user experience are described.  

- **High Level Design (Section 4):** This section provides a high-level design of the system. The structures and functions of the main modules are discussed in broad terms. The basic roles of each module, their functions, and the relationships between the modules are summarized.  

- **Low Level Design (Section 5):** This section delves into the detailed design of each module. It explains how each module operates, including the algorithms used and the data flows. Technical details of each module are provided.  

- **Database Design (Section 6):** This section explains the database design. It provides information on the database structure, relationships, tables, and how the database will be organized. Entity-relationship diagrams, tables, and their relationships are detailed.  

- **References (Section 7):** The final section lists all the sources and references cited throughout the document. It includes technical documents, libraries, and other relevant materials used.

### 1.6 Version History

| Version No | Description of Change          | Date          |
|------------|-------------------------------|---------------|
| 1.0        | Initial Release               | 16.12.2024    |
| 1.1        | Updated activity diagrams     | 22.12.2024    |
| 1.2        | Last version                  | 27.12.2024    |

## 2. Architecture
![image](https://github.com/user-attachments/assets/4d2d3398-441f-4e18-9b34-8a84a427ecd7)

*(Figure 1: Hardware Diagram)*

### 2.1 Clients

#### 2.1.1 Mobile Phones / Tablets

**Minimum Requirements:**

- **OS:** Android 10.0 or iOS 13.0 and above.  
- **RAM:** Minimum 2 GB (recommended 4 GB or more).  
- **Storage:** At least 150 MB available space.  
- **Network:** Active internet connection (Wi-Fi or 4G/5G recommended).  

### 2.2 Application Server

**Minimum Requirements:**

- **OS:** Ubuntu 20.04 LTS or Windows Server 2019.  
- **CPU:** Quad-core processor.  
- **RAM:** Minimum 8 GB.  
- **Storage:** At least 500 GB available space.  
- **Network:** High-speed internet connection with static IP.  

### 2.3 Database Server

**Minimum Requirements:**

- **OS:** Ubuntu 20.04 LTS or Windows Server 2019.  
- **CPU:** Quad-core processor.  
- **RAM:** Minimum 16 GB.  
- **Storage:** At least 1 TB SSD.  
- **Network:** High-speed internet connection.
## 3. User Interface

### 3.1 Login Page

![image](https://github.com/user-attachments/assets/effc91d8-acdf-4198-9103-8ca897cc2817)

*(Figure 2: Login Page)*

| **Title**              | SenseAI                                                                 |
|------------------------|-------------------------------------------------------------------------|
| **E-mail Field**       | Field where the user will enter his/her e-mail address. Accepts data only in e-mail format. |
| **Password Field**     | The field where the user will enter the password. The characters are displayed hiddenly.   |
| **Remember Me Checkbox** | Provides the option for the user to remember their login information.    |
| **Sign In Button**     | The main action button that allows the user to log in.                  |
| **Google Login Icon**  | Icon that allows you to log in with a Google account.                   |
| **Sign Up Link**       | Referral link for user to create account                                |
| **Forgot Password Link** | Allows the user to go to the reset screen when they forget their password. |

### 3.2 Sign up Page
![image](https://github.com/user-attachments/assets/d11cea0d-144e-4e5f-ad27-87e167a87229)

*(Figure 3: Sign up Page)*

| **Title**              | SenseAI                                                                 |
|------------------------|-------------------------------------------------------------------------|
| **Username Field**     | Textbox for entering the user's username.                               |
| **E-mail Field**       | Field where the user will enter his/her e-mail address. Accepts data only in e-mail format. |
| **Password Field**     | The field where the user will enter the password. The characters are displayed hiddenly.   |
| **Checkbox**           | Checkbox labeled "I have read and agree to the terms of service". Users must check this box before signing up. |
| **Sign Up Button**     | Main button for account creation, highlighted in purple.               |
| **Google Sign-Up Button** | Secondary button with Google icon for signing up via Google authentication. |
| **Sign In Link**       | Text link for existing users to navigate to the login page. Label: "You already have an account? Sign in" |

### 3.3 Main Page

![image](https://github.com/user-attachments/assets/da269824-d42b-48cc-a6e0-2020277b9664)

*(Figure 4: Main Page)*

| **Title**               | SenseAI                                                                 |
|-------------------------|-------------------------------------------------------------------------|
| **Chat History Section** | Button with text and a right arrow for accessing previous chat sessions. Label: "Chat history". |
| **My Inbox Section**    | Button with text for accessing a note-taking feature. Placeholder: "Write down your thoughts". |
| **Self-Care**           | A section displaying gradient-colored cards/buttons representing various self-care activities or tools. |
| **Home Button**         | Tab with a home icon for navigating to the main page.                 |
| **Chat Button**         | Tab with a chat bubble icon for accessing chat page.                  |
| **User Profile Button** | Tab with a user icon for seeing account details.                     |
| **3 Dots Button**       | Tab with 3 dots icon for managing account.                           |

### 3.4 AI Chat Page

![image](https://github.com/user-attachments/assets/66660a71-772e-45e9-a906-fb7efbdfca71)

*(Figure 5: AI Chat Page)*

| **Title**                 | SenseAI                                                                 |
|---------------------------|-------------------------------------------------------------------------|
| **Date and time**         | Shows last conversation time.                                          |
| **Paperclip Button**      | Shows the options for the type of data to be sent.                    |
| **Moon Button**           | Button that changes dark mode/light mode.                             |
| **Heart Rhythm Button**   | Chatbot allows biometric data collection.                             |
| **Camera Button**         | Chatbot allows to get photo data.                                     |
| **Video Button**          | Chatbot allows to get video data.                                     |
| **Microphone Button**     | Receives voice data from the user for the text-to-speech feature.     |
| **Purple Speech Bubble**  | Shows the query sent by the user to the chatbot.                      |
| **Gray Speech Bubble**    | Shows the answers the chatbot returns to the user.                   |
| **Keyboard**              | Used to receive text data from the user.                              |
| **Back Button**           | Redirects to the previous page.                                       |

### 3.5 Chat History Page

![image](https://github.com/user-attachments/assets/3b651da7-43a4-4d6b-9a2a-1d2cc3fcd62e)

*(Figure 6: Chat History Page)*

| **Title**                 | SenseAI                                                                 |
|---------------------------|-------------------------------------------------------------------------|
| **Sub-Title**             | Recent chats                                                          |
| **Title(in box)**         | Shows the title of the chat.                                          |
| **Date**                  | Shows the chat’s date.                                                |
| **Pen Button**            | Edit the chat.                                                       |
| **Bin Button**            | Delete the chat.                                                     |
| **Search Button**         | Search the chat from the chats.                                      |
| **Sub-Title (Previous 7 days)** | List of previous chats organized by week.                      |
| **Plus Button**           | Redirects to the chat page to add a new chat.                         |
| **Back Button**           | Redirects previous page.                                              |

### 3.6 User Profile Page

![image](https://github.com/user-attachments/assets/7ef902d2-f148-463c-986f-aaa4bcee1706)

*(Figure 7: User Profile Page)*

| **Title**                 | Hey, [username]                                                       |
|---------------------------|-------------------------------------------------------------------------|
| **Sub-Title (Last Conversation)** | Date and time of the last conversation.                      |
| **Sub-Title (Mood)**      | Displays the user's mood type and corresponding icon.                 |
| **Sub-Title (We talked about...)** | Shows the latest chat topic.                                 |
| **Start Conversation Title** | Option to start a new conversation.                               |
| **Sub-Title (How are you feeling today?)** | Mood selection icons for the user.                 |
| **Navigation Buttons**    | Buttons to navigate between Home, Chat, Profile, and Settings tabs. |

### 3.7 Admin Pages

#### 3.7.1 Admin Panel

![image](https://github.com/user-attachments/assets/be40316b-1874-4a66-a879-1aee0b7ee8f0)

*(Figure 8: Admin Panel Page)*

| **Title**                 | Hey, [username]                                                       |
|---------------------------|-------------------------------------------------------------------------|
| **Sub-Title**             | Admin Panel                                                          |
| **Settings Button**       | Tab for managing account.                                            |
| **Review User Record**    | Shows user record page to admin.                                     |
| **User Access Control Button** | Shows user access control page to admin.                      |

#### 3.7.2 User Record Page

![image](https://github.com/user-attachments/assets/07fa68a3-ea85-4c6b-b18b-f7f8b51c9361)

*(Figure 9: User Record Page)*

| **Title**                 | Hey, [username]                                                       |
|---------------------------|-------------------------------------------------------------------------|
| **Sub-Title**             | User Record                                                          |
| **Record Field**          | Shows the record information of users.                               |
| **Query Contents**        | Redirected query content page.                                       |
| **Log in/Log out actions** | Redirected log in/out actions page.                                  |
| **Settings Button**       | Tab for managing account.                                            |

#### 3.7.3 Query Page

![image](https://github.com/user-attachments/assets/f10d6dc4-d692-4dce-803c-1bd7551917d3)

*(Figure 10: Query Page)*

| **Title**                 | Query Content                                                        |
|---------------------------|-------------------------------------------------------------------------|
| **Query Button**          | Shows the queries to admin. Tab to see information about query.       |
| **Settings Button**       | Tab for managing account.                                            |

#### 3.7.4 Log Information Page

![image](https://github.com/user-attachments/assets/3b07bc62-b15a-4e54-b3bf-41442dfe4389)

*(Figure 11: Log Information Page)*

| **Title**                 | Log Information                                                      |
|---------------------------|-------------------------------------------------------------------------|
| **Log Details**           | Displays details of the logs including timestamps and user actions.   |
| **Search Logs**           | Search functionality for specific log entries.                       |
| **Export Logs**           | Option to export logs for external review or backup.                 |

#### 3.7.5 User Access Control Page

![image](https://github.com/user-attachments/assets/0e673053-5569-40af-8e30-3be74a9b819e)

*(Figure 12: User Access Control Page)*

| **Title**                 | User Access Control                                                  |
|---------------------------|-------------------------------------------------------------------------|
| **User List**             | Displays the list of all users with their access rights.             |
| **Edit Permissions**      | Option to edit user access permissions.                              |
| **Add/Remove Users**      | Buttons to add or remove users from the system.                      |
| **Save Changes**          | Button to save changes made to user access settings.                 |

#### 3.7.6 Configuration Page

| **Title**                 | Configuration Settings                                               |
|---------------------------|-------------------------------------------------------------------------|
| **System Preferences**    | Options to configure system-level preferences.                       |
| **Update Settings**       | Button to apply updates to configuration changes.                    |
| **Reset to Default**      | Option to reset all settings to their default values.                |

*(Figure 13: Configuration Page)*

### 3.8 Forgot Password Pages

| **Title**                 | Forgot Password                                                      |
|---------------------------|-------------------------------------------------------------------------|
| **E-mail Input Field**    | Field to input the registered e-mail address.                        |
| **Submit Button**         | Button to send a password reset link to the entered e-mail address.  |
| **Back Button**           | Redirects to the login page.                                          |

*(Figure 14: Forgot Password Page)*

### 3.9 Settings Page

| **Title**                 | Settings                                                            |
|---------------------------|-------------------------------------------------------------------------|
| **Profile Settings**      | Options to update user profile information.                         |
| **Notification Settings** | Options to configure notification preferences.                      |
| **Language Settings**     | Option to change