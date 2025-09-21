# Python Programming Projects

This repository contains four beginner-friendly Python projects that demonstrate various programming concepts and practical applications.

## Projects Overview

### 1. 🔐 Random Password Generator (`password_generator.py`)
- **Description**: Generate secure random passwords with customizable options
- **Features**: 
  - Customizable password length
  - Include/exclude character types (uppercase, lowercase, digits, special characters)
  - Generate multiple passwords at once
  - Password strength tips
- **Skills Learned**: String manipulation, random module, user input validation

### 2. 🌤️ Weather App (`weather_app.py`)
- **Description**: Get current weather information for any city
- **Features**: 
  - Current weather data (with API integration)
  - Demo mode with mock data
  - Formatted weather display
  - Temperature, humidity, wind speed, and more
- **Skills Learned**: API integration, JSON handling, error handling, class design
- **Note**: Requires free API key from OpenWeatherMap for live data

### 3. 🎙️ Voice Assistant (`voice_assistant.py`)
- **Description**: A voice-controlled assistant that can perform various tasks
- **Features**: 
  - Speech recognition and text-to-speech
  - Voice commands for time, date, web search
  - Open applications
  - Tell jokes and provide help
  - Text mode alternative
- **Skills Learned**: Speech processing, system integration, natural language processing basics
- **Dependencies**: `pip install speechrecognition pyttsx3 pyaudio`

### 4. 📊 BMI Calculator (`bmi_calculator.py`)
- **Description**: GUI application to calculate Body Mass Index with history tracking
- **Features**: 
  - Metric and Imperial unit support
  - BMI calculation and health categorization
  - Health advice based on BMI
  - Save and view calculation history
  - User-friendly GUI
- **Skills Learned**: GUI development with tkinter, file I/O, data persistence

## Installation

1. **Clone this repository:**
```bash
git clone https://github.com/yourusername/python-projects.git
cd python-projects
```

2. **Install dependencies:**
```bash
pip install -r requirements.txt
```

3. **For Voice Assistant additional setup:**
   - Windows: Usually works out of the box
   - Linux: `sudo apt install portaudio19-dev python3-pyaudio`
   - macOS: `brew install portaudio`

## Usage

### Running Individual Projects

**Password Generator:**
```bash
python password_generator.py
```

**Weather App:**
```bash
python weather_app.py
```

**Voice Assistant:**
```bash
python voice_assistant.py
```

**BMI Calculator:**
```bash
python bmi_calculator.py
```

## Project Structure

```
python-projects/
│
├── password_generator.py    # Random password generator
├── weather_app.py          # Weather information app
├── voice_assistant.py      # Voice-controlled assistant
├── bmi_calculator.py       # BMI calculator with GUI
├── requirements.txt        # Python dependencies
├── README.md              # This file
└── bmi_history.json       # Created automatically by BMI calculator
```

## Learning Objectives

These projects cover essential Python concepts:

- **Basic Programming**: Variables, loops, conditionals, functions
- **Object-Oriented Programming**: Classes, methods, inheritance
- **External Libraries**: Working with third-party packages
- **API Integration**: Making HTTP requests, handling JSON
- **GUI Development**: Creating user interfaces with tkinter
- **File I/O**: Reading from and writing to files
- **Error Handling**: Try-catch blocks, input validation
- **System Integration**: Running system commands, accessing hardware

## Customization Ideas

### Password Generator
- Add password complexity scoring
- Create a GUI version
- Add password manager features

### Weather App  
- Add weather forecasting
- Create a GUI interface
- Add weather alerts and notifications

### Voice Assistant
- Add more voice commands
- Integrate with smart home devices
- Add AI conversation capabilities

### BMI Calculator
- Add weight tracking graphs
- Include fitness goal setting
- Add calorie calculator

## Contributing

Feel free to contribute to this project by:
1. Adding new features to existing projects
2. Creating additional beginner projects
3. Improving code documentation
4. Fixing bugs or issues

## License

This project is open source and available under the [MIT License](LICENSE).

## Troubleshooting

### Common Issues

**Voice Assistant not working:**
- Ensure microphone permissions are granted
- Check if `pyaudio` is properly installed
- Try running in text mode first

**Weather App showing errors:**
- Get a free API key from [OpenWeatherMap](https://openweathermap.org/api)
- Use demo mode for testing without API key

**BMI Calculator not opening:**
- Ensure tkinter is installed (usually comes with Python)
- Try running from command line to see error messages

## Resources

- [Python Documentation](https://docs.python.org/3/)
- [OpenWeatherMap API](https://openweathermap.org/api)
- [Tkinter Tutorial](https://docs.python.org/3/library/tkinter.html)
- [Speech Recognition Library](https://pypi.org/project/SpeechRecognition/)

---

**Happy Coding! 🐍✨**
