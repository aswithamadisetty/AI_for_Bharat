# JanSaathi AI – Requirements Document

## 1. Introduction

JanSaathi AI is an offline-capable, multilingual intelligent assistant designed to help Indian citizens access government services and information. The system operates entirely on local infrastructure without requiring internet connectivity, API keys, or cloud services. It provides essential services including profile management, scheme eligibility checking, fraud detection, document scanning, and complaint registration.

## 2. Purpose of the System

The primary purpose of JanSaathi AI is to:

- Enable citizens to access government service information offline
- Provide a simple interface for checking eligibility for government schemes
- Help users identify potentially fraudulent messages
- Digitize physical documents through OCR technology
- Allow citizens to register and track complaints
- Support multiple Indian languages for inclusive access
- Operate independently without external dependencies

## 3. System Overview

JanSaathi AI is a locally-hosted web application built using FastAPI and SQLite. The system processes all requests on the local machine, stores data in a local database, and uses open-source tools for text processing, language detection, and optical character recognition. The architecture supports future scalability while maintaining offline-first operation.

## 4. Functional Requirements

### 4.1 User Profile Creation and Management

**FR-1.1**: The system shall allow users to create a profile with the following information:
- Full name
- Age
- State of residence
- Income level (annual)
- Category (General, OBC, SC, ST, EWS)
- Occupation

**FR-1.2**: The system shall store user profiles in a local SQLite database.

**FR-1.3**: The system shall assign a unique profile ID to each user upon creation.

**FR-1.4**: The system shall validate all required fields before creating a profile.

### 4.2 Scheme Eligibility Checking

**FR-2.1**: The system shall implement rule-based logic to check eligibility for government schemes based on:
- Age criteria
- Income criteria
- Category criteria
- State-specific criteria
- Occupation criteria

**FR-2.2**: The system shall maintain a local database of government schemes with their eligibility rules.

**FR-2.3**: The system shall return a list of eligible schemes for a given profile.

**FR-2.4**: The system shall provide basic information about each eligible scheme including:
- Scheme name
- Brief description
- Eligibility criteria matched

### 4.3 Fraud Message Detection

**FR-3.1**: The system shall analyze text messages for potential fraud indicators using keyword matching.

**FR-3.2**: The system shall identify common fraud patterns including:
- Requests for OTP, PIN, or password
- Urgent payment demands
- Suspicious links or phone numbers
- Impersonation of government officials
- Prize or lottery scams

**FR-3.3**: The system shall return a risk assessment (Low, Medium, High) for each message.

**FR-3.4**: The system shall provide specific reasons for flagging a message as potentially fraudulent.

### 4.4 Document Scanning Using OCR

**FR-4.1**: The system shall accept image files (JPEG, PNG) for OCR processing.

**FR-4.2**: The system shall use Tesseract OCR to extract text from uploaded images.

**FR-4.3**: The system shall return the extracted text to the user.

**FR-4.4**: The system shall handle OCR errors gracefully and inform users if text extraction fails.

### 4.5 Complaint Registration and Storage

**FR-5.1**: The system shall allow users to register complaints with the following information:
- Profile ID
- Complaint category
- Complaint description
- Date of submission

**FR-5.2**: The system shall store complaints in a local SQLite database.

**FR-5.3**: The system shall assign a unique complaint ID to each registered complaint.

**FR-5.4**: The system shall timestamp each complaint with the submission date and time.

### 4.6 Multilingual Input Handling

**FR-6.1**: The system shall detect the language of user input text using the langdetect library.

**FR-6.2**: The system shall support detection of major Indian languages including:
- Hindi
- English
- Bengali
- Tamil
- Telugu
- Marathi
- Gujarati
- Kannada
- Malayalam
- Punjabi

**FR-6.3**: The system shall return the detected language code to the user.

### 4.7 Smart Automated Responses

**FR-7.1**: The system shall provide keyword-based automated responses to common queries.

**FR-7.2**: The system shall match user questions against a predefined knowledge base of FAQs.

**FR-7.3**: The system shall return relevant information based on keyword matching.

**FR-7.4**: The system shall handle queries related to:
- Government schemes
- Document requirements
- Complaint procedures
- General assistance

### 4.8 Offline System Operation

**FR-8.1**: The system shall operate without requiring internet connectivity.

**FR-8.2**: The system shall not depend on external APIs or cloud services.

**FR-8.3**: The system shall store all data locally on the host machine.

**FR-8.4**: The system shall process all requests using local computational resources.

## 5. Non-Functional Requirements

### 5.1 Performance

**NFR-1.1**: The system shall respond to API requests within 2 seconds under normal load.

**NFR-1.2**: OCR processing shall complete within 5 seconds for standard document images (< 5MB).

**NFR-1.3**: The system shall support at least 10 concurrent users on standard hardware.

**NFR-1.4**: Database queries shall execute within 500 milliseconds.

### 5.2 Reliability

**NFR-2.1**: The system shall maintain 99% uptime during operational hours.

**NFR-2.2**: The system shall handle errors gracefully without crashing.

**NFR-2.3**: The system shall validate all inputs to prevent data corruption.

**NFR-2.4**: The system shall maintain data integrity in the SQLite database.

### 5.3 Usability

**NFR-3.1**: The API shall provide clear and descriptive error messages.

**NFR-3.2**: The system shall use standard HTTP status codes for responses.

**NFR-3.3**: API endpoints shall follow RESTful conventions.

**NFR-3.4**: The system shall provide comprehensive API documentation.

### 5.4 Portability

**NFR-4.1**: The system shall run on Windows, Linux, and macOS operating systems.

**NFR-4.2**: The system shall require only Python 3.9+ and standard dependencies.

**NFR-4.3**: The system shall use cross-platform compatible libraries.

**NFR-4.4**: The system shall store data in a portable SQLite database format.

### 5.5 Security

**NFR-5.1**: The system shall validate all user inputs to prevent injection attacks.

**NFR-5.2**: The system shall sanitize file uploads to prevent malicious file execution.

**NFR-5.3**: The system shall store data securely in the local database.

**NFR-5.4**: The system shall not expose sensitive information in error messages.

## 6. System Constraints

**C-1**: The system must operate without internet connectivity.

**C-2**: The system must not use any paid APIs or services.

**C-3**: The system must not require API keys or authentication tokens for external services.

**C-4**: The system must use only open-source technologies.

**C-5**: The system must store all data locally using SQLite.

**C-6**: The system must process all requests on the local machine.

**C-7**: The system must not send data to external servers or cloud platforms.

## 7. Hardware and Software Requirements

### 7.1 Minimum Hardware Requirements

- Processor: Dual-core CPU (2.0 GHz or higher)
- RAM: 4 GB
- Storage: 1 GB free disk space
- Display: Any standard display for accessing the API

### 7.2 Recommended Hardware Requirements

- Processor: Quad-core CPU (2.5 GHz or higher)
- RAM: 8 GB
- Storage: 5 GB free disk space
- Display: Any standard display for accessing the API

### 7.3 Software Requirements

- Operating System: Windows 10+, Linux (Ubuntu 20.04+), or macOS 10.15+
- Python: Version 3.9 or higher
- Tesseract OCR: Version 4.0 or higher
- SQLite: Version 3.0 or higher (included with Python)

### 7.4 Python Dependencies

- FastAPI
- Uvicorn
- pytesseract
- Pillow
- langdetect
- SQLite3 (standard library)

## 8. Assumptions and Dependencies

### 8.1 Assumptions

**A-1**: Users have basic knowledge of using web APIs or will access the system through a frontend interface.

**A-2**: Users have access to a computer or device capable of running Python applications.

**A-3**: Tesseract OCR is properly installed and configured on the host system.

**A-4**: Government scheme data is manually curated and updated in the local database.

**A-5**: Fraud detection patterns are based on common known scam techniques.

**A-6**: Users will provide accurate information when creating profiles.

### 8.2 Dependencies

**D-1**: The system depends on Tesseract OCR for document scanning functionality.

**D-2**: The system depends on the langdetect library for language detection.

**D-3**: The system depends on Pillow for image processing.

**D-4**: The system depends on FastAPI and Uvicorn for the web server.

**D-5**: The system depends on SQLite for data persistence.

## 9. Acceptance Criteria

### 9.1 Profile Management

**AC-1.1**: Users can successfully create a profile with all required fields.

**AC-1.2**: Each profile receives a unique ID upon creation.

**AC-1.3**: Profile data is correctly stored in the SQLite database.

**AC-1.4**: Invalid profile data is rejected with appropriate error messages.

### 9.2 Scheme Eligibility

**AC-2.1**: The system correctly identifies eligible schemes based on user profile data.

**AC-2.2**: Eligibility rules are accurately applied for age, income, category, and state criteria.

**AC-2.3**: The system returns a list of all matching schemes with relevant details.

**AC-2.4**: The system handles profiles with no eligible schemes gracefully.

### 9.3 Fraud Detection

**AC-3.1**: The system correctly identifies high-risk fraud patterns in messages.

**AC-3.2**: The system provides specific reasons for flagging messages.

**AC-3.3**: The system assigns appropriate risk levels (Low, Medium, High).

**AC-3.4**: The system processes fraud checks within 1 second.

### 9.4 OCR Processing

**AC-4.1**: The system successfully extracts text from clear document images.

**AC-4.2**: The system supports JPEG and PNG image formats.

**AC-4.3**: The system handles OCR failures gracefully with error messages.

**AC-4.4**: OCR processing completes within 5 seconds for standard images.

### 9.5 Complaint Management

**AC-5.1**: Users can successfully register complaints with all required information.

**AC-5.2**: Each complaint receives a unique ID and timestamp.

**AC-5.3**: Complaint data is correctly stored in the SQLite database.

**AC-5.4**: The system validates complaint data before storage.

### 9.6 Language Detection

**AC-6.1**: The system correctly detects the language of input text.

**AC-6.2**: The system supports detection of at least 10 major Indian languages.

**AC-6.3**: The system returns the detected language code.

**AC-6.4**: Language detection completes within 500 milliseconds.

### 9.7 Smart Responses

**AC-7.1**: The system provides relevant responses to common queries.

**AC-7.2**: The system matches keywords accurately against the knowledge base.

**AC-7.3**: The system handles unmatched queries gracefully.

**AC-7.4**: Response generation completes within 1 second.

### 9.8 Offline Operation

**AC-8.1**: The system operates fully without internet connectivity.

**AC-8.2**: All data is stored and retrieved from the local SQLite database.

**AC-8.3**: No external API calls are made during operation.

**AC-8.4**: The system runs on standard local hardware without cloud dependencies.

### 9.9 System Performance

**AC-9.1**: API endpoints respond within 2 seconds under normal load.

**AC-9.2**: The system handles at least 10 concurrent requests.

**AC-9.3**: Database operations complete within 500 milliseconds.

**AC-9.4**: The system maintains stability during extended operation.

### 9.10 Error Handling

**AC-10.1**: The system provides clear error messages for all failure scenarios.

**AC-10.2**: The system does not crash when encountering invalid inputs.

**AC-10.3**: The system validates all inputs before processing.

**AC-10.4**: The system logs errors for debugging purposes.
