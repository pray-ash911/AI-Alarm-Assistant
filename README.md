# Smart Alarm - AI-Powered Conversational Alarm Assistant

An intelligent chatbot application that allows users to set, manage, and interact with alarms through natural language conversation. Built with Flask, TinyBERT for NLP, and a Finite State Machine for dialogue management.

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [API Endpoints](#api-endpoints)
- [How It Works](#how-it-works)
- [Database Schema](#database-schema)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

## Features

### Core Functionality
- **Natural Language Processing** - Understand user intent and extract entities using TinyBERT
- **Conversational AI** - Context-aware dialogue management with Finite State Machine (FSM)
- **Smart Alarm Management** - Create, update, cancel, and manage alarms
- **Slot Filling** - Guide users through multi-turn conversations to collect all required information
- **Input Validation** - Robust validation for times (AM/PM, 24h formats), dates, and repeat patterns

### Alarm Features
- Set alarms with custom labels (e.g., "workout", "meeting")
- Specify alarm times in multiple formats (7 AM, 14:30, noon, etc.)
- Schedule for specific dates (today, tomorrow, Monday, etc.)
- Set recurring alarms (daily, weekly, weekdays, specific days)
- Snooze/extend alarms by custom durations
- View all active alarms
- Enable/disable and stop alarms

### User Experience
- Interactive web-based chat interface
- Real-time alarm notifications and checks
- Personalized responses with user name recognition
- Conversational acknowledgments and confirmations
- Help menu with available commands
- Session-based conversation persistence

## Tech Stack

| Component | Technology |
|-----------|------------|
| **Backend** | Flask (Python 3.7+) |
| **NLP Models** | TinyBERT (Transformers) |
| **Dialogue Management** | Custom FSM (Finite State Machine) |
| **Database** | SQLite3 |
| **Frontend** | HTML5, CSS3, JavaScript (Vanilla) |
| **Alarm Management** | Python datetime & custom AlarmManager |
| **Environment** | Python venv |

## Project Structure

```
smart-alarm/
├── app.py                    # Flask application and routes
├── alarm_manager.py          # Alarm management logic
├── models/
│   ├── fsm.py               # Finite State Machine for dialogue
│   ├── intent_model.py       # Intent classification model
│   └── ner_model.py          # Named Entity Recognition model
├── static/
│   └── script.js            # Frontend JavaScript
├── templates/
│   └── index.html           # Chat UI
├── alarms.db                # SQLite database (auto-created)
├── .gitignore               # Git ignore rules
└── README.md                # This file
```

## Installation

### Prerequisites
- Python 3.7 or higher
- pip (Python package manager)
- Virtual environment (recommended)

### Step 1: Clone the Repository

```bash
git clone https://github.com/yourusername/smart-alarm.git
cd smart-alarm
```

### Step 2: Create Virtual Environment

```bash
# On Windows
python -m venv venv
venv\Scripts\activate

# On macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Initialize Database

```bash
python
>>> from alarm_manager import AlarmManager
>>> manager = AlarmManager()
>>> manager.init_db()
>>> exit()
```

## Configuration

### Environment Variables

Create a `.env` file in the project root:

```env
FLASK_ENV=development
FLASK_APP=app.py
SECRET_KEY=your-secure-secret-key-here
DATABASE=alarms.db
DEBUG=True
```

### Flask Settings

Edit `app.py` to customize:

```python
app.secret_key = 'your-secret-key-here'  # Change for production
DEBUG = True  # Set to False in production
PORT = 5000  # Change port if needed
```

## Usage

### Running the Application

```bash
python app.py
```

The application will start at `http://localhost:5000`

### Interacting with the Chatbot

Open your browser and navigate to `http://localhost:5000`

#### Example Conversations

**Setting an Alarm:**
```
User: Set a workout alarm for 7 AM tomorrow
Bot: Got it! What should I label this alarm as?
User: workout
Bot: Perfect! Let me confirm...
     Alarm: 'workout'
     Time: 7:00 AM
     Date: tomorrow
     Should I go ahead? (yes/no)
User: yes
Bot: Done! Your alarm is all set.
```

**Showing Alarms:**
```
User: Show my alarms
Bot: Your alarms:
     • workout at 7:00 AM tomorrow
     • meeting at 2:30 PM today (repeat: daily)
```

**Updating an Alarm:**
```
User: Change my workout alarm to 8 AM
Bot: Which alarm should I update?
User: workout
Bot: What's the new time?
User: 8 AM
Bot: All set! Your alarm is now at 8:00 AM.
```

## API Endpoints

### Chat Endpoint

**POST** `/chat`

Send a message to the chatbot.

**Request:**
```json
{
  "message": "set alarm for 7 AM"
}
```

**Response:**
```json
{
  "response": "Bot's conversational response",
  "intent": "set_alarm",
  "entities": {
    "time": "7:00 AM",
    "label": "alarm"
  },
  "sql": "INSERT INTO alarms (...) VALUES (...)"
}
```

### Alarms Management

**GET** `/alarms` - Retrieve all alarms

**POST** `/alarms` - Create a new alarm

**PUT** `/alarms/<id>` - Update an alarm

**DELETE** `/alarms/<id>` - Delete an alarm

**GET** `/check-alarms` - Check for triggering alarms

**POST** `/alarms/delete-by-criteria` - Delete alarms by criteria

**POST** `/alarms/update-by-criteria` - Update alarms by criteria

## How It Works

### Conversation Flow

```
1. User Input
   ↓
2. Intent Detection (TinyBERT)
   ↓
3. Entity Extraction/NER (TinyBERT)
   ↓
4. FSM Processing
   - Context analysis
   - Slot filling
   - Validation
   ↓
5. Action Execution
   - Database operations
   - Alarm management
   ↓
6. Response Generation
   - Conversational response
   - SQL query display
   ↓
7. Frontend Display
```

### FSM States

- **IDLE** - Waiting for user input
- **COLLECTING_ENTITIES** - Gathering missing information for slots
- **CONFIRMING** - Asking user to confirm the action
- **EXECUTING** - Processing the alarm action

### Intent Types

- `set_alarm` - Create a new alarm
- `cancel_alarm` - Delete an existing alarm
- `update_alarm` - Modify alarm details
- `show_alarms` - Display all alarms
- `extend_alarm` - Snooze an alarm
- `repeat_alarm` - Set repeat pattern
- `start_alarm` - Activate an alarm
- `stop_alarm` - Deactivate an alarm

```

## Troubleshooting

### Issue: Models not loading

**Solution:** Ensure TinyBERT is installed and model files are in the correct path.

```bash
pip install transformers torch
```

### Issue: Database locked

**Solution:** Close any other processes accessing `alarms.db` or restart the Flask server.

### Issue: Alarms not triggering

**Solution:** 
- Ensure the `/check-alarms` endpoint is being called
- Check browser console for JavaScript errors
- Verify system time is correct

### Issue: Intent not recognized

**Solution:**
- Try rephrasing your command
- Check if the NER model is loaded correctly
- Review model training data

### Issue: Port 5000 already in use

**Solution:** Change the port in `app.py`:

```python
if __name__ == '__main__':
    app.run(debug=True, port=5001)
```

## Performance Tips

- Use **production-grade WSGI server** (Gunicorn, Waitress) instead of Flask development server
- Implement **caching** for model inference
- Use **database indices** on frequently queried columns
- Consider **async processing** for alarm checks using Celery
- Enable **gzip compression** in production

## Development

### Running Tests

```bash
pytest tests/
```

### Code Style

Follow PEP 8 guidelines:

```bash
flake8 .
black .
```

### Logging

Enable detailed logging:

```python
import logging
logging.basicConfig(level=logging.DEBUG)
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## Future Enhancements

- [ ] Multi-language support
- [ ] Integration with system notifications
- [ ] Smart repeat patterns (e.g., "every weekday")
- [ ] Alarm sound customization
- [ ] User accounts and cloud sync
- [ ] Mobile app (iOS/Android)
- [ ] Advanced NLP with fine-tuned models
- [ ] Alarm statistics and analytics

## Known Limitations

- Single-user session model (no multi-user support)
- In-memory FSM storage (lost on server restart)
- No persistent user profiles
- Limited to text-based interaction
- Model inference may be slow on CPU

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For issues, feature requests, or questions:

- Open an issue on GitHub
- Contact: your-email@example.com
- Documentation: See `/docs` folder

---

**Built with Flask & AI**

