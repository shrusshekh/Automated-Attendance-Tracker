# Automated-Attendance-Tracker

This project automates attendance tracking for students by calculating total session durations in Google Sheets and highlighting rows for students who meet or exceed 45 minutes. It was designed to save time and reduce manual effort, making it easy to identify students who fulfill attendance requirements.

## **Technology Used**
- Google Apps Script (JavaScript-based)
- Google Sheets API

## **How It Works**
1. Prepare a Google Sheet with the following columns: Name, Duration (attendance time in minutes)
2. Add attendance records for each session in the sheet.
3. Run the script via the custom menu: Attendance Tools → Highlight 45+ Minutes

The script will:
- Calculate the total duration per student across all rows.
- Highlight rows in light green (#C6EFCE) for students with ≥ 45 minutes of attendance.
- Reset rows to default background if the total is below 45 minutes.
