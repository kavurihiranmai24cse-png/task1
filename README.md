# Telemetry Data Conversion Project

## 📌 Overview
This project converts telemetry data from two different input formats into a single unified JSON format.

## 📂 Project Structure
project/
├── main.py
├── data-1.json
├── data-2.json
├── data-result.json
└── README.md

## 🔄 Input Formats

### Format 1 (data-1.json)
- Contains a nested `device` object
- Timestamp is in ISO 8601 format (string)
- Location fields are separate (country, city, etc.)

### Format 2 (data-2.json)
- Flat structure
- Timestamp is already in milliseconds
- Location is a single string (slash-separated)

## 🎯 Output Format
The final output (data-result.json) includes:
- `deviceID`
- `deviceType`
- `timestamp` (in milliseconds)
- `location` (structured object)
- `data` (status and temperature)

## ⚙️ Implementation Details

### Functions

#### convertFromFormat1(jsonObject)
- Converts ISO timestamp to milliseconds
- Extracts values from nested objects
- Groups location fields into one object

#### convertFromFormat2(jsonObject)
- Splits location string into structured fields
- Maps flat fields into unified format

### Encoding Fix
All JSON files are read using UTF-8 encoding to avoid decoding errors:
```python
open(file, "r", encoding="utf-8")
