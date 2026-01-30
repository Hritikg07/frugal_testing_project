# Dynamic Quiz Application with Timer and Result Analysis

A comprehensive quiz application built with PHP, HTML, CSS, and JavaScript featuring dynamic question loading, countdown timers, and detailed result analysis with charts.

## Features

- **Multiple Categories**: Choose from General Knowledge, Science, History, and Technology
- **Difficulty Levels**: Easy, Medium, and Hard options
- **Countdown Timer**: 30 seconds per question with visual countdown indicator
- **Dynamic Question Loading**: Questions loaded dynamically via AJAX
- **Question Navigation**: Navigate between questions with Previous/Next buttons
- **Auto-submit**: Automatic submission when timer reaches zero
- **Detailed Results**: 
  - Score percentage display
  - Correct/Incorrect answer breakdown
  - Time spent per question visualization
  - Answer distribution charts
  - Detailed question-by-question review

## Project Structure

```
.
├── index.php              # Landing page with category/difficulty selection
├── quiz.php               # Main quiz page with timer and questions
├── results.php            # Results page with charts and analysis
├── api/
│   ├── get_questions.php  # API endpoint to fetch questions
│   └── check_answers.php  # API endpoint to validate answers
├── data/
│   └── questions.json     # Question database (JSON format)
└── assets/
    ├── css/
    │   └── style.css      # Main stylesheet with responsive design
    └── js/
        ├── main.js        # Landing page logic
        ├── quiz.js        # Quiz functionality and timer
        └── results.js     # Results display and charts
```

## Installation

1. Ensure you have a PHP server running (Apache/Nginx with PHP 7.4+)
2. Place the project files in your web server directory
3. Ensure the `data/` directory is writable (if you plan to modify questions)
4. Open `index.php` in your browser

## Usage

1. **Start Quiz**: 
   - Select a category (General, Science, History, or Technology)
   - Choose difficulty level (Easy, Medium, or Hard)
   - Click "Start Quiz"

2. **Take Quiz**:
   - Answer each question within 30 seconds
   - Use Previous/Next buttons to navigate
   - Timer automatically advances when time runs out
   - Click "Submit Quiz" when finished

3. **View Results**:
   - See your overall score
   - Review correct/incorrect answers
   - Analyze time spent per question
   - View detailed breakdown of each question

## Technical Details

### Backend (PHP)
- RESTful API endpoints for question retrieval and answer validation
- JSON-based question storage
- Session-based result storage

### Frontend (JavaScript)
- Vanilla JavaScript (no frameworks)
- Chart.js for data visualization
- Responsive design with CSS Grid and Flexbox
- Smooth animations and transitions

### Timer Functionality
- SVG-based circular progress indicator
- Color changes based on time remaining (green → yellow → red)
- Automatic question advancement on timeout

## Browser Compatibility

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Testing with Selenium

The application is designed to be testable with Selenium WebDriver. Key elements have proper IDs and classes for automation:

- Landing page: `#startQuizBtn`, `#category`, `#difficulty`
- Quiz page: `#questionText`, `.option-item`, `#nextBtn`, `#submitBtn`
- Results page: `#scoreValue`, `#correctCount`, `#incorrectCount`

### Sample Test Scenarios

1. **Landing Page Verification**: Verify URL and page title
2. **Start Quiz**: Click start button and verify first question appears
3. **Answer Selection**: Select answers for each question
4. **Submit Quiz**: Click submit and verify results page loads
5. **Score Verification**: Verify correct/incorrect counts and total score

## Customization

### Adding Questions
Edit `data/questions.json` to add new questions. Follow the existing structure:

```json
{
  "category": {
    "difficulty": [
      {
        "id": "unique_id",
        "question": "Your question?",
        "options": ["Option 1", "Option 2", "Option 3", "Option 4"],
        "correct_answer": "Option 1"
      }
    ]
  }
}
```

### Changing Timer Duration
Modify the `timeRemaining` variable in `assets/js/quiz.js` (default: 30 seconds)

### Styling
All styles are in `assets/css/style.css`. CSS variables at the top allow easy color customization.

## License

This project is created for educational and commercial purposes.
