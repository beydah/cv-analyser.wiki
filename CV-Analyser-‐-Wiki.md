# CV Analyser - Wiki

## Table of Contents
1. [Overview](#overview)
2. [Features](#features)
3. [Installation Guide](#installation-guide)
4. [User Guide](#user-guide)
5. [Technical Documentation](#technical-documentation)
6. [Database Schema](#database-schema)
7. [API Reference](#api-reference)
8. [Troubleshooting](#troubleshooting)
9. [FAQ](#frequently-asked-questions)
10. [Contributing](#contributing)
11. [License](#license)

## Overview

CV Analyser is a Windows desktop application designed to streamline the recruitment process by automatically analyzing and ranking CVs based on keyword matching and relevance scoring. It helps HR professionals and recruiters efficiently filter through large numbers of resumes to identify the most suitable candidates.

## Features

### Core Functionality
- **Batch Processing**: Analyze multiple CVs simultaneously
- **Keyword-based Analysis**: Automatic ranking based on keyword relevance
- **Custom Weighting**: Adjust importance of different CV sections
- **Result Export**: Save filtered CVs with ranking information
- **Preview Functionality**: Quick view of CV contents

### User Interface
- Intuitive Windows Forms interface
- Drag-and-drop support for CV uploads
- Responsive design with real-time updates
- Dark/Light theme support

### Data Management
- Local SQL database for CV storage
- Search and filter capabilities
- Export functionality for results
- Data backup and restore options

## Installation Guide

### System Requirements
- **Operating System**: Windows 7 or later
- **.NET Framework**: 4.7.2 or later
- **Database**: SQL Server Express LocalDB (included with Visual Studio)
- **RAM**: Minimum 4GB (8GB recommended)
- **Storage**: 500MB free disk space

### Step-by-Step Installation
1. Download the latest release from the repository
2. Run the installer (Setup.exe) as administrator
3. Follow the installation wizard instructions
4. Complete the initial setup wizard
5. Launch the application

### First-Time Setup
1. Configure database connection (if not using default LocalDB)
2. Set up user account and preferences
3. Import initial CVs for analysis

## User Guide

### Getting Started
1. **Launch the Application**
   - Double-click the CV Analyser desktop shortcut
   - Or run `CV_Analyser.exe` from the installation directory

2. **User Authentication**
   - Log in with your credentials
   - First-time users should register a new account

### Basic Operations

#### Adding CVs
1. Click "Add CVs" button or drag and drop PDF files
2. Select the source directory containing CVs
3. The system will automatically process and index the files

#### Analyzing CVs
1. Enter relevant keywords in the search field
2. Adjust analysis parameters (threshold, weights)
3. Click "Analyze" to start the process
4. View results in the main grid

#### Managing Results
- Sort by any column
- Filter by score, date, or other criteria
- Preview CVs directly in the application
- Export results to Excel or PDF

## Technical Documentation

### Architecture
```
CV Analyser Architecture:
├── Presentation Layer (Windows Forms)
│   ├── Forms
│   ├── User Controls
│   └── View Models
├── Business Logic Layer
│   ├── Services
│   ├── Models
│   └── Utilities
└── Data Access Layer
    ├── Repositories
    ├── Entities
    └── Database Context
```

### Key Components
- **PDF Parser**: Extracts text from PDF documents
- **Text Analyzer**: Processes and tokenizes text
- **Scoring Engine**: Calculates relevance scores
- **Database Manager**: Handles data persistence
- **UI Controller**: Manages user interactions

## Database Schema

### Main Tables
- **Users**: User accounts and authentication
- **Resumes**: CV information and metadata
- **Keywords**: Search terms and their weights
- **Analyses**: Analysis results and history

### Relationships
- One-to-Many: User -> Resumes
- Many-to-Many: Resumes <-> Keywords
- One-to-Many: User -> Analyses

## API Reference

### Public Methods

#### ResumeService
- `List<Resume> AnalyzeResumes(string directoryPath, List<string> keywords)`
- `double CalculateScore(Resume resume, List<string> keywords)`
- `void ExportResults(List<Resume> results, string outputPath)`

#### DatabaseService
- `bool Connect(string connectionString)`
- `List<Resume> GetResumes(int userId)`
- `bool SaveAnalysis(AnalysisResult result)`

## Troubleshooting

### Common Issues

#### PDF Processing Errors
- **Issue**: Unable to read PDF files
  - **Solution**: Ensure PDFs are not password protected
  - **Solution**: Update iTextSharp to the latest version

#### Database Connection Issues
- **Issue**: Cannot connect to database
  - **Solution**: Verify SQL Server service is running
  - **Solution**: Check connection string in App.config

### Error Codes
| Code | Description | Resolution |
|------|-------------|------------|
| 1001 | PDF Read Error | Check file format and permissions |
| 2001 | Database Connection Failed | Verify database server status |
| 3001 | Authentication Failed | Check username and password |

## Frequently Asked Questions

### General
**Q: What file formats are supported?**
A: Currently, only PDF format is supported for CVs.

**Q: Is there a limit to the number of CVs I can analyze?**
A: No hard limit, but performance may degrade with very large numbers of CVs.

### Technical
**Q: How is the relevance score calculated?**
A: The score is based on keyword frequency, document length, and term importance.

**Q: Can I customize the scoring algorithm?**
A: Yes, you can adjust weights in the configuration file.

## Contributing

### How to Contribute
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Code Style
- Follow C# coding conventions
- Use meaningful variable and method names
- Include XML documentation for public members
- Write unit tests for new features

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support

For support, please open an issue in the GitHub repository or contact the development team at info.beydahsaglam@gmail.com.
