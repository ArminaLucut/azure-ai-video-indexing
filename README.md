# AI-Based Video Content Indexing – Microsoft Azure
 
## Project Overview
 
This academic team project explores the use of Microsoft Azure cloud services for automated video content analysis and structured data processing.
 
The purpose of the project is to extract relevant information from video files, such as scenes, speech transcripts, keywords and visual labels, and organize it into a relational database for further analysis and content retrieval.
 
## Project Objectives
 
- Analyze video content using cloud-based AI services.

- Extract relevant information from multimedia files.

- Transform JSON data into structured records.

- Integrate processed data into a relational database.

- Support efficient video content search.

- Evaluate indexing quality, processing time and resource costs.
 
## Technologies Used
 
- Microsoft Azure

- Azure Data Lake Storage Gen2

- Azure AI Video Indexer

- Azure Data Factory

- Mapping Data Flows

- Azure SQL Database

- SQL

- JSON and CSV
 
## System Architecture
 
The system integrates cloud storage, artificial intelligence services, data processing and relational database technologies.
 
![System Architecture](screenshots/architecture.png)
 
The main components of the architecture are:
 
- Azure Data Lake Storage Gen2 – storage of video files, catalog metadata and JSON results.

- Azure AI Video Indexer – extraction of relevant video insights.

- Azure Data Factory – processing and transformation of extracted information.

- Azure SQL Database – storage of structured data for querying and analysis.
 
## Current Implementation
 
### 1. Cloud Storage and Data Catalog
 
The initial implementation includes:
 
- Configuration of Microsoft Azure resources.

- Upload of five MP4 video files and a CSV catalog.

- Integration of catalog metadata into Azure SQL Database.

- Prevention of duplicate records through the Upsert operation.
 
### 2. Video Content Analysis
 
The first video was analyzed using Azure AI Video Indexer to extract information about its visual and audio content.
 
#### Keywords and Visual Labels
 
Keywords and visual labels were automatically identified to describe the main elements of the video.
 
![Keywords and Labels](screenshots/video_labels.png)
 
#### Speech Transcription
 
Speech content was automatically converted into text, including timestamps associated with different video segments.
 
![Video Transcription](screenshots/video_transcription.png)
 
### 3. JSON Data Transformation
 
Azure Data Factory Mapping Data Flows were used to transform the exported JSON data into a structured format.
 
The transformation process includes:
 
- Flattening nested JSON structures.

- Extracting video scene information.

- Converting timestamps.

- Preparing records for database integration.
 
![Mapping Data Flow](screenshots/mapping_data_flow.png)
 
### 4. Relational Database Integration
 
The transformed scene information was inserted into Azure SQL Database.
 
A SQL query was executed to verify the successful integration of all 11 detected scenes.
 
![SQL Results](screenshots/sql_results.png)
 
## Current Results
 
The initial video analysis produced:
 
- 11 detected scenes

- 27 transcription entries

- 15 keywords displayed in Azure AI Video Indexer

- Automatically generated visual labels
 
All 11 scenes were successfully transformed and stored in Azure SQL Database.
 
At the current stage, video indexing and JSON file transfer are performed manually.
 
## Future Development
 
The next stage of the project will focus on:
 
- Automating the video indexing and data processing workflow.

- Indexing the remaining video files.

- Integrating speech transcripts and visual labels into the database.

- Developing keyword-based video search functionality.

- Evaluating indexing quality using Precision, Recall and F1-score.

- Analyzing processing performance and cloud resource costs.
 
## Project Status
 
**Ongoing Academic Team Project (2026–2027)**
 
The first implementation stage (E1) has been completed.
 
Additional functionality, workflow automation and experimental evaluation are planned for the second stage (E2).
 
## Academic Context
 
- Technical University of Cluj-Napoca

- Faculty of Electronics, Telecommunications and Information Technology

- Master's Degree – Technologies, Systems and Applications for e-Activities

- Course: Cloud Data Engineering

 
