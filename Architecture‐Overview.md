# Architecture Overview

## System Architecture

The application is composed of two main components:

1. Chrome Extension (Frontend)
2. Flask REST API (Backend)

## Data Flow

User clicks "Summarize" in the extension popup
→ Popup sends message to content script
→ Content script extracts YouTube URL
→ REST API request sent to backend
→ Transcript fetched and summarized
→ Summary returned and displayed in popup

## Design Decisions
- Separation of frontend and backend improves maintainability
- REST API allows easy replacement of NLP models
- Content scripts are used to access page-level information
