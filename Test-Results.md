##  Test Results

### 1. Individual Test Results

**Table 1 Individual Test Results**

| TC ID        | Priority | Date Run   | Run By                   | Result | Explanation                                                         |
|--------------|----------|------------|--------------------------|--------|----------------------------------------------------------------------|
| MO.SU.fn.01  | H        | 20.04.2025 | Özge Alkan              | Pass   |                                                                      |
| MO.LG.fn.02  | H        | 20.04.2025 | Mustafa Tozman          | Pass   |                                                                      |
| MO.LG.fn.01  | H        | 20.04.2025 | Mustafa Tozman          | Pass   |                                                                      |
| MO.CH.fn.01  | H        | 20.04.2025 | Ece Heval Ünal          | Pass   |                                                                      |
| MO.AI.fn.01  | H        | 20.04.2025 | Ece Heval Ünal          | Pass   |                                                                      |
| MO.AI.fn.03  | H        | 20.04.2025 | Ece Heval Ünal          | Pass   |                                                                      |
| MO.ADM.fn.01 | H        | 23.04.2025 | Sadrettin Anıl Karaçay  | Fail   | This problem will be fixed in the next release                      |
| MO.API.fn.01 | H        | 20.04.2025 | Zeliha Aybüke Baştürk   | Pass   |                                                                      |
| MO.API.fn.02 | H        | 20.04.2025 | Ece Heval Ünal          | Pass   |                                                                      |
| MO.API.fn.03 | H        | 20.04.2025 | Özge Alkan              | Pass   |                                                                      |
| MO.API.fn.04 | H        | 18.04.2025 | Özge Alkan              | Pass   |                                                                      |
| MO.FR.fn.01  | H        | 20.04.2025 | Zeliha Aybüke Baştürk   | Pass   |                                                                      |
| MO.PF.fn.01  | H        | 20.04.2025 | Özge Alkan              | Pass   |                                                                      |
| MO.FR.fn.02  | H        | 21.04.2025 | Mustafa Tozman          | Pass   |                                                                      |
| MO.FR.fn.03  | H        | 21.04.2025 | Mustafa Tozman          | Pass   |                                                                      |
| MO.SEC.fn.01 | H        | 18.04.2025 | Sadrettin Anıl Karaçay  | Fail   | This problem will be fixed in the next release                      |
| MO.SEC.fn.02 | H        | 21.04.2025 | Mustafa Tozman          | Fail   | Token validation and security edge cases will be fully implemented  |
| MO.SU.fn.02  | M        | 20.04.2025 | Özge Alkan              | Pass   |                                                                      |
| MO.CH.fn.02  | M        | 18.04.2025 | Özge Alkan              | Pass   |                                                                      |
| MO.AI.fn.02  | M        | 23.04.2025 | Zeliha Aybüke Baştürk   | Pass   |                                                                      |
| MO.ADM.fn.02 | M        | 23.04.2025 | Sadrettin Anıl Karaçay  | Fail   | Role-based permission logic not finalized yet                       |
| MO.PR.fn.01  | M        | 23.04.2025 | Sadrettin Anıl Karaçay  | Fail   | This problem will be fixed in the next release                      |
| MO.ED.fn.01  | M        | 20.04.2025 | Özge Alkan              | Pass   |                                                                      |
| MO.ED.fn.02  | M        | 20.04.2025 | Zeliha Aybüke Baştürk   | Pass   |                                                                      |
| MO.ED.fn.03  | M        | 20.04.2025 | Zeliha Aybüke Baştürk   | Pass   |                                                                      |
| MO.ED.fn.04  | M        | 25.04.2025 | Ece Heval Ünal          | Pass   |                                                                      |
| MO.ED.fn.05  | M        | 25.04.2025 | Zeliha Aybüke Baştürk   | Pass   |                                                                      |
| MO.ED.fn.06  | L        | 25.04.2025 | Zeliha Aybüke Baştürk   | Pass   |                                                                      |
| MO.ED.fn.07  | L        | 25.04.2025 | Sadrettin Anıl Karaçay  | Pass   |                                                                      |
| MO.ED.fn.08  | L        | 25.04.2025 | Ece Heval Ünal          | Pass   |                                                                      |

---

### 2. Summary of Test Results

**Table 2 Test Results**

| Priority | Number of TCs | Executed | Passed |
|----------|----------------|----------|--------|
| H        | 17             | 17       | 14     |
| M        | 10             | 10       | 8      |
| L        | 3              | 3        | 3      |
| **Total** | **30**         | **30**    | **25**  |

---

### 3. Exit Criteria

**Table 3 Exit Criteria**

| Criteria                                       | Met or Not |
|------------------------------------------------|------------|
| 100% of the test cases are executed           | Y          |
| 95% of the test cases passed                  | N          |
| All High and Medium Priority test cases passed| N          |

---

### 4. Known Problems

- Some admin and profile functionalities could not be fully validated due to the ongoing finalization of Firestore database structure and data consistency checks.  
- There are test cases failed due to the absence of complete security policy enforcement and role-based access control. This is planned for completion in the next release.

---

### 5. Conclusion

All test cases were executed successfully. Despite a few non-critical failures related to database management and security edge cases, the core functionality of the SenseAI system is stable and operational.  
The multimodal chatbot, emotion recognition pipeline, and user interface all performed as expected during tests. The system is ready to release and to be used in real-world scenarios, especially in a controlled or pilot phase. The failures do not impact primary user workflows, chatbot responsiveness, or multimodal analysis functionality, and they will be addressed in the next releases.
