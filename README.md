# Student Registration System

A standalone desktop application for managing student registrations with image upload capabilities.

## Features
- **Modern UI**: Clean and professional light-themed interface.
- **Roll Number Tracking**: Automatic generation and tracking of student roll numbers.
- **Image Upload Support**: Supports `.jpg`, `.jpeg`, and `.png` formats.
- **Auto-Naming**: Uploaded student photos are automatically saved using the student's name for easy identification.
- **Data Persistence**: Saves student data to `Student_data.xlsx`.
- **Portability**: Standalone executable (`.exe`) that works on any Windows device without pre-installed software.

## Installation

### Method 1: Use the Executable (Recommended)
1. Navigate to the `dist` folder.
2. Run `reg. form.exe`.
3. The app will automatically create necessary folders (`Student Images`) and database files on first run.

### Method 2: Running from Source
If you want to run the Python script directly:

1. **Install Python**: Ensure Python 3.x is installed on your system.
2. **Install Dependencies**:
   Open your terminal/command prompt and run:
   ```bash
   pip install -r requirements.txt
   ```
3. **Run the App**:
   ```bash
   python "reg. form.py"
   ```

## Folder Structure
- `reg. form.py`: Main source code.
- `requirements.txt`: List of required Python libraries.
- `Student_data.xlsx`: Excel file where all student data is stored.
- `Student Images/`: Folder where student profile pictures are saved (named by Student Name).
- `dist/reg. form.exe`: The standalone application.

## Development / Rebuilding EXE
To rebuild the executable yourself:
```bash
pyinstaller --noconsole --onefile --add-data "search.png;." --add-data "layer5.png;." --add-data "upload.png;." "reg. form.py"
```

## License
MIT License
