# JanSaathi AI – Design Document

## 1. Overview

JanSaathi AI is an offline-capable intelligent assistant system designed to provide government service information and assistance to Indian citizens. The system is built using a local client-server architecture with FastAPI as the backend framework and SQLite as the database. All processing occurs locally without external dependencies, ensuring complete offline operation.

The design emphasizes simplicity, reliability, and practical implementation using open-source technologies. The system provides core functionalities including profile management, scheme eligibility checking, fraud detection, OCR processing, complaint management, language detection, and automated responses.

## 2. System Architecture

### 2.1 Architecture Overview

JanSaathi AI follows a local client-server architecture:

```
┌─────────────────────────────────────────────────────────┐
│                    Client Layer                         │
│             (Web Browser / API Client)        │
└─────────────────────┬───────────────────────────────────┘
                      │ HTTP/REST API
                      │
┌─────────────────────▼───────────────────────────────────┐
│                 FastAPI Server                          │
│  ┌──────────────────────────────────────────────────┐  │
│  │           API Endpoint Layer                     │  │
│  └──────────────────┬───────────────────────────────┘  │
│                     │                                   │
│  ┌──────────────────▼───────────────────────────────┐  │
│  │         Business Logic Layer                     │  │
│  │  - Profile Manager                               │  │
│  │  - Scheme Eligibility Engine                     │  │
│  │  - Fraud Detection Engine                        │  │
│  │  - OCR Processor                                 │  │
│  │  - Complaint Manager                             │  │
│  │  - Language Detector                             │  │
│  │  - Smart Response Engine                         │  │
│  └──────────────────┬───────────────────────────────┘  │
│                     │                                   │
│  ┌──────────────────▼───────────────────────────────┐  │
│  │         Data Access Layer                        │  │
│  └──────────────────┬───────────────────────────────┘  │
└─────────────────────┼───────────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────────┐
│              SQLite Database                            │
│  - profiles table                                       │
│  - complaints table                                     │
│  - schemes.json (local scheme data)                              │
└─────────────────────────────────────────────────────────┘
```

### 2.2 Local Processing Model

All data processing occurs on the local machine:
- No external API calls
- No cloud service dependencies
- No internet connectivity required
- All data stored in local SQLite database
- All computations performed using local CPU and memory

## 3. Technology Stack

### 3.1 Core Technologies

| Component | Technology | Version | Purpose |
|-----------|-----------|---------|---------|
| Backend Framework | FastAPI | Latest | REST API server |
| Web Server | Uvicorn | Latest | ASGI server |
| Database | SQLite | 3.0+ | Local data storage |
| OCR Engine | Tesseract OCR | 4.0+ | Document text extraction |
| Image Processing | Pillow | Latest | Image handling |
| Language Detection | langdetect | Latest | Text language identification |
| Programming Language | Python | 3.9+ | Core implementation |

### 3.2 Standard Libraries

- sqlite3: Database operations
- json: Data serialization
- datetime: Timestamp management
- os: File system operations
- re: Pattern matching for fraud detection

## 4. Module Design

### 4.1 Profile Management Module

**Purpose**: Handle user profile creation and storage.

**Components**:
- Profile data model (Pydantic)
- Profile validation logic
- Database insertion operations
- Unique ID generation

**Key Functions**:
- `create_profile(profile_data)`: Creates and stores a new user profile
- `validate_profile(profile_data)`: Validates profile fields
- `generate_profile_id()`: Generates unique profile identifier

**Data Flow**:
1. Receive profile data from API endpoint
2. Validate required fields
3. Generate unique profile ID
4. Store in SQLite database
5. Return profile ID to client

### 4.2 Scheme Eligibility Module

**Purpose**: Determine eligible government schemes based on user profile.

**Components**:
- Rule-based eligibility engine
- Scheme database (hardcoded or SQLite)
- Matching algorithm
- Result formatter

**Key Functions**:
- `check_eligibility(profile_id)`: Checks schemes for a profile
- `apply_rules(profile, scheme)`: Applies eligibility rules
- `get_eligible_schemes(profile)`: Returns list of matching schemes

**Eligibility Rules**:
- Age-based criteria (e.g., age >= 18, age <= 60)
- Income-based criteria (e.g., income < 100000)
- Category-based criteria (e.g., SC, ST, OBC, EWS)
- State-based criteria (e.g., state == "Maharashtra")
- Occupation-based criteria (e.g., occupation == "Farmer")

**Data Flow**:
1. Receive profile ID from API endpoint
2. Retrieve profile from database
3. Iterate through scheme rules
4. Match profile against each scheme's criteria
5. Collect eligible schemes
6. Return formatted results

### 4.3 Fraud Detection Module

**Purpose**: Analyze messages for potential fraud indicators.

**Components**:
- Keyword matching engine
- Pattern recognition logic
- Risk assessment algorithm
- Fraud pattern database

**Key Functions**:
- `detect_fraud(message)`: Analyzes message for fraud
- `check_keywords(message)`: Matches against fraud keywords
- `assess_risk(indicators)`: Calculates risk level
- `generate_warnings(indicators)`: Creates warning messages

**Fraud Indicators**:
- OTP/PIN/Password requests
- Urgent payment demands
- Suspicious URLs or phone numbers
- Government official impersonation
- Prize/lottery scams
- Bank account requests
- Threatening language

**Risk Levels**:
- Low: 0-2 indicators
- Medium: 3-4 indicators
- High: 5+ indicators

**Data Flow**:
1. Receive message text from API endpoint
2. Convert to lowercase for matching
3. Check against fraud keyword patterns
4. Count matching indicators
5. Assess risk level
6. Generate specific warnings
7. Return risk assessment and warnings

### 4.4 OCR Processing Module

**Purpose**: Extract text from document images.

**Components**:
- Image validation
- Tesseract OCR integration
- Text extraction logic
- Error handling

**Key Functions**:
- `process_image(image_file)`: Extracts text from image
- `validate_image(image_file)`: Validates image format and size
- `extract_text(image)`: Calls Tesseract OCR
- `clean_text(raw_text)`: Cleans extracted text

**Supported Formats**:
- JPEG (.jpg, .jpeg)
- PNG (.png)

**Data Flow**:
1. Receive image file from API endpoint
2. Validate file format and size
3. Load image using Pillow
4. Pass image to Tesseract OCR
5. Extract text
6. Clean and format text
7. Return extracted text

### 4.5 Complaint Management Module

**Purpose**: Register and store user complaints.

**Components**:
- Complaint data model (Pydantic)
- Complaint validation logic
- Database insertion operations
- Unique ID generation
- Timestamp management

**Key Functions**:
- `register_complaint(complaint_data)`: Creates and stores complaint
- `validate_complaint(complaint_data)`: Validates complaint fields
- `generate_complaint_id()`: Generates unique complaint identifier
- `add_timestamp()`: Adds submission timestamp

**Data Flow**:
1. Receive complaint data from API endpoint
2. Validate required fields
3. Generate unique complaint ID
4. Add timestamp
5. Store in SQLite database
6. Return complaint ID to client

### 4.6 Language Detection Module

**Purpose**: Identify the language of user input text.

**Components**:
- langdetect library integration
- Language code mapping
- Error handling for ambiguous text

**Key Functions**:
- `detect_language(text)`: Detects language of input text
- `map_language_code(code)`: Maps ISO code to language name

**Supported Languages**:
- Hindi (hi)
- English (en)
- Bengali (bn)
- Tamil (ta)
- Telugu (te)
- Marathi (mr)
- Gujarati (gu)
- Kannada (kn)
- Malayalam (ml)
- Punjabi (pa)

**Data Flow**:
1. Receive text from API endpoint
2. Pass text to langdetect library
3. Receive language code
4. Map code to language name
5. Return language information

### 4.7 Smart Response Module

**Purpose**: Provide automated responses to common queries.

**Components**:
- Keyword matching engine
- FAQ knowledge base
- Response templates
- Fallback responses

**Key Functions**:
- `generate_response(query)`: Generates response to query
- `match_keywords(query)`: Matches query against knowledge base
- `get_best_match(matches)`: Selects most relevant response

**Knowledge Base Categories**:
- Government schemes information
- Document requirements
- Complaint procedures
- General assistance
- Eligibility criteria

**Data Flow**:
1. Receive query from API endpoint
2. Convert to lowercase for matching
3. Extract keywords
4. Match against knowledge base
5. Select best matching response
6. Return response or fallback message

## 5. Database Design

### 5.1 Database Technology

- Database: SQLite
- Location: Local file system (jansaathi.db)
- Access: Python sqlite3 module

### 5.2 Schema Design

#### profiles Table

```sql
CREATE TABLE profiles (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    profile_id TEXT UNIQUE NOT NULL,
    name TEXT NOT NULL,
    age INTEGER NOT NULL,
    state TEXT NOT NULL,
    income INTEGER NOT NULL,
    category TEXT NOT NULL,
    occupation TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**Fields**:
- `id`: Auto-incrementing primary key
- `profile_id`: Unique identifier (e.g., "PROF-12345")
- `name`: User's full name
- `age`: User's age in years
- `state`: State of residence
- `income`: Annual income in INR
- `category`: Social category (General, OBC, SC, ST, EWS)
- `occupation`: User's occupation
- `created_at`: Profile creation timestamp

#### complaints Table

```sql
CREATE TABLE complaints (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    complaint_id TEXT UNIQUE NOT NULL,
    profile_id TEXT NOT NULL,
    category TEXT NOT NULL,
    description TEXT NOT NULL,
    status TEXT DEFAULT 'Registered',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (profile_id) REFERENCES profiles(profile_id)
);
```

**Fields**:
- `id`: Auto-incrementing primary key
- `complaint_id`: Unique identifier (e.g., "COMP-12345")
- `profile_id`: Reference to user profile
- `category`: Complaint category
- `description`: Detailed complaint description
- `status`: Complaint status (default: "Registered")
- `created_at`: Complaint submission timestamp

### 5.3 Database Operations

**Initialization**:
- Create database file on first run
- Create tables if they don't exist
- Set up indexes for performance

**CRUD Operations**:
- INSERT: Add new profiles and complaints
- SELECT: Retrieve profile and complaint data
- UPDATE: Modify complaint status (future)
- DELETE: Remove records (future, with caution)

## 6. API Design

### 6.1 API Endpoint Specifications

#### POST /create-profile

**Purpose**: Create a new user profile

**Request Body**:
```json
{
    "name": "string",
    "age": integer,
    "state": "string",
    "income": integer,
    "category": "string",
    "occupation": "string"
}
```

**Response** (200 OK):
```json
{
    "status": "success",
    "profile_id": "PROF-12345",
    "message": "Profile created successfully"
}
```

**Error Response** (400 Bad Request):
```json
{
    "status": "error",
    "message": "Validation error description"
}
```

#### POST /check-schemes

**Purpose**: Check eligible schemes for a profile

**Request Body**:
```json
{
    "profile_id": "PROF-12345"
}
```

**Response** (200 OK):
```json
{
    "status": "success",
    "profile_id": "PROF-12345",
    "eligible_schemes": [
        {
            "scheme_name": "PM-KISAN",
            "description": "Financial support for farmers",
            "criteria_matched": ["occupation", "income"]
        }
    ]
}
```

**Error Response** (404 Not Found):
```json
{
    "status": "error",
    "message": "Profile not found"
}
```

#### POST /fraud-check

**Purpose**: Analyze message for fraud indicators

**Request Body**:
```json
{
    "message": "string"
}
```

**Response** (200 OK):
```json
{
    "status": "success",
    "risk_level": "High",
    "indicators_found": 5,
    "warnings": [
        "Message requests OTP or PIN",
        "Contains urgent payment demand"
    ]
}
```

#### POST /scan-document

**Purpose**: Extract text from document image

**Request**: Multipart form data with image file

**Response** (200 OK):
```json
{
    "status": "success",
    "extracted_text": "Document text content..."
}
```

**Error Response** (400 Bad Request):
```json
{
    "status": "error",
    "message": "Invalid image format or OCR failed"
}
```

#### POST /file-complaint

**Purpose**: Register a new complaint

**Request Body**:
```json
{
    "profile_id": "PROF-12345",
    "category": "string",
    "description": "string"
}
```

**Response** (200 OK):
```json
{
    "status": "success",
    "complaint_id": "COMP-67890",
    "message": "Complaint registered successfully"
}
```

#### POST /ask

**Purpose**: Get automated response to query

**Request Body**:
```json
{
    "query": "string"
}
```

**Response** (200 OK):
```json
{
    "status": "success",
    "response": "Automated response text...",
    "language_detected": "en"
}
```

### 6.2 API Standards

- Protocol: HTTP (Localhost Only)
- Format: JSON
- Method: POST for all endpoints (simplicity)
- Status Codes: 200 (success), 400 (bad request), 404 (not found), 500 (server error)
- CORS: Enabled for local development

## 7. System Workflow

### 7.1 User Profile Creation Workflow

1. User submits profile data via /create-profile endpoint
2. System validates all required fields
3. System generates unique profile ID
4. System stores profile in SQLite database
5. System returns profile ID to user
6. User can now use profile ID for other services

### 7.2 Scheme Eligibility Check Workflow

1. User submits profile ID via /check-schemes endpoint
2. System retrieves profile from database
3. System iterates through all available schemes
4. System applies eligibility rules for each scheme
5. System collects all matching schemes
6. System returns list of eligible schemes with details

### 7.3 Fraud Detection Workflow

1. User submits message text via /fraud-check endpoint
2. System converts message to lowercase
3. System checks for fraud keywords and patterns
4. System counts matching indicators
5. System calculates risk level
6. System generates specific warnings
7. System returns risk assessment

### 7.4 Document Scanning Workflow

1. User uploads image via /scan-document endpoint
2. System validates image format and size
3. System loads image using Pillow
4. System passes image to Tesseract OCR
5. Tesseract extracts text from image
6. System cleans and formats extracted text
7. System returns text to user

### 7.5 Complaint Registration Workflow

1. User submits complaint data via /file-complaint endpoint
2. System validates profile ID exists
3. System validates complaint fields
4. System generates unique complaint ID
5. System adds timestamp
6. System stores complaint in database
7. System returns complaint ID to user

## 8. Error Handling Strategy

### 8.1 Input Validation Errors

- Validate all required fields before processing
- Return 400 Bad Request with descriptive error message
- Specify which field failed validation

### 8.2 Database Errors

- Catch SQLite exceptions
- Log error details for debugging
- Return 500 Internal Server Error with generic message
- Ensure database connection is properly closed

### 8.3 OCR Processing Errors

- Validate image format before processing
- Catch Tesseract exceptions
- Return 400 Bad Request if image is invalid
- Return 500 Internal Server Error if OCR fails

### 8.4 File Upload Errors

- Validate file size and format
- Reject files exceeding size limit
- Return 400 Bad Request with specific error
- Clean up temporary files

### 8.5 General Error Handling

- Use try-except blocks for all critical operations
- Log all errors with timestamps
- Never expose internal system details in error messages
- Provide user-friendly error descriptions

## 9. Security Design

### 9.1 Input Validation

- Validate all user inputs against expected formats
- Sanitize text inputs to prevent injection attacks
- Limit file upload sizes
- Validate file types before processing

### 9.2 SQL Injection Prevention

- Use parameterized queries for all database operations
- Never concatenate user input into SQL strings
- Validate profile IDs and complaint IDs

### 9.3 File Upload Security

- Restrict allowed file types (JPEG, PNG only)
- Limit file size (e.g., 10MB maximum)
- Validate file headers, not just extensions
- Store uploaded files in secure directory

### 9.4 Data Privacy

- Store only necessary user information
- No sensitive data like passwords or financial details
- Local storage ensures data doesn't leave the machine
- Data is stored locally in SQLite without external transmission.

### 9.5 API Security

- Currently, the system is designed for single-user local deployment.
  Advanced security features are planned for future versions.
- Add request size limits
- Validate Content-Type headers

## 10. Performance Considerations

### 10.1 Database Optimization

- Create indexes on frequently queried fields (profile_id, complaint_id)
- Use efficient database connection handling
- Optimize query patterns
- Regular database maintenance (VACUUM)

### 10.2 OCR Performance

- Limit image size to reduce processing time
- Use appropriate Tesseract configuration
- Process images asynchronously (future)
- Cache OCR results if same document uploaded multiple times

### 10.3 Memory Management

- Stream large files instead of loading entirely into memory
- Clean up temporary files after processing
- Limit concurrent request handling based on available resources

### 10.4 Response Time Optimization

- Keep business logic simple and efficient
- Minimize database queries per request
- Use efficient data structures
- Profile code to identify bottlenecks

## 11. Local Deployment Strategy

### 11.1 Installation Steps

1. Install Python 3.9 or higher
2. Install Tesseract OCR
3. Clone or download project repository
4. Install Python dependencies: `pip install -r requirements.txt`
5. Initialize database: Run initialization script
6. Start server: `uvicorn main:app --reload`
7. Access API at http://localhost:8000

### 11.2 Configuration

- Server host: localhost (127.0.0.1)
- Server port: 8000 (configurable)
- Database location: ./jansaathi.db
- Log level: INFO (configurable)
- CORS: Enabled for local development

### 11.3 Directory Structure

```
jansaathi-ai/
├── main.py                 # FastAPI application entry point
├── models.py               # Pydantic data models
├── database.py             # Database operations
├── modules/
│   ├── profile_manager.py
│   ├── scheme_checker.py
│   ├── fraud_detector.py
│   ├── ocr_processor.py
│   ├── complaint_manager.py
│   ├── language_detector.py
│   └── smart_response.py
├── data/
│   └── schemes.json        # Government schemes data
├── uploads/                # Temporary file uploads
├── jansaathi.db           # SQLite database
├── requirements.txt        # Python dependencies
└── README.md              # Documentation
```

### 11.4 Running the System

**Development Mode**:
```bash
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

**Production Mode**:
```bash
uvicorn main:app --host 0.0.0.0 --port 8000 --workers 1
```

### 11.5 Testing

- Manual API testing using tools like Postman or curl
- Unit tests for individual modules
- Integration tests for API endpoints
- OCR testing with sample documents
- Fraud detection testing with sample messages

## 12. Limitations

### 12.1 Current Limitations

1. **Scheme Data**: Government schemes must be manually curated and updated
2. **Language Support**: Language detection only; no translation capability
3. **OCR Accuracy**: Depends on image quality and Tesseract capabilities
4. **Fraud Detection**: Rule-based only; no machine learning
5. **Smart Responses**: Keyword matching only; no natural language understanding
6. **Scalability**: Limited by local hardware resources
7. **No Authentication**: No user authentication or authorization system
8. **No Real-time Updates**: Scheme data requires manual updates
9. **Limited Concurrency**: Performance degrades with many concurrent users
10. **No Mobile App**: API only; requires separate frontend development

### 12.2 Future Enhancements

1. **Machine Learning**: Implement ML models for fraud detection and smart responses
2. **Translation**: Add multilingual translation capabilities
3. **Authentication**: Implement user authentication and session management
4. **Real-time Sync**: Add mechanism for scheme data updates
5. **Mobile App**: Develop native mobile applications
6. **Advanced OCR**: Support more document types and languages
7. **Analytics**: Add usage analytics and reporting
8. **Notification System**: Implement complaint status notifications
9. **Search Functionality**: Add search for schemes and complaints
10. **Export Features**: Allow data export for users

### 12.3 Known Issues

1. **Tesseract Dependency**: Requires separate installation of Tesseract OCR
2. **Language Detection Accuracy**: May fail on very short text or mixed-language content
3. **Fraud Detection False Positives**: May flag legitimate messages as fraudulent
4. **OCR Quality**: Poor image quality results in inaccurate text extraction
5. **No Data Backup**: No automated backup mechanism for SQLite database
6. **Limited Error Recovery**: Some errors may require server restart

### 12.4 Mitigation Strategies

1. **Documentation**: Provide clear installation and setup instructions
2. **Error Handling**: Implement comprehensive error handling and logging
3. **Validation**: Strict input validation to prevent data corruption
4. **Testing**: Thorough testing of all modules before deployment
5. **User Guidance**: Provide clear API documentation and usage examples
6. **Monitoring**: Implement basic logging for troubleshooting
7. **Backup Recommendations**: Document manual backup procedures for users
