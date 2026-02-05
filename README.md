# Itinerary Planner - V0

An intelligent travel itinerary planner that generates personalized travel recommendations using Google's Gemini AI API. This is the initial release (V0) focused on core functionality.

## Overview

Itinerary Planner is a CLI application that takes user preferences and generates detailed, personalized travel itineraries using AI. It's built with Go for fast execution and clean code architecture.

## Features

- **AI-Powered Recommendations**: Leverages Google Gemini 2.5 Flash for intelligent itinerary generation
- **Personalized Planning**: Considers destination, travel dates, companion type, trip style, and interests
- **Structured Output**: Generates beautifully formatted markdown files with trip metadata and day-by-day breakdown
- **Secure Configuration**: Environment-based API key management with .env support
- **Interactive CLI**: User-friendly command-line interface for trip input

## Tech Stack

- **Language**: Go 1.21+
- **AI/LLM**: Google Gemini API (gemini-2.5-flash)
- **Configuration**: Environment variables (.env file)
- **Output Format**: Markdown (.md)

## Prerequisites

- Go 1.21 or higher
- Google API Key (free tier available)
- Active internet connection

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/itinerary-planner.git
cd itinerary-planner
```

### 2. Get Your Google API Key

1. Visit [Google AI Studio](https://aistudio.google.com/app/apikey)
2. Click **Create API Key**
3. Copy the generated key

### 3. Setup Environment

Create a `.env` file in the project root:

```bash
touch .env
```

Add your API key:

```env
GOOGLE_API_KEY=your_api_key_here
```

### 4. Build & Run

```bash
go run main.go
```

## Usage

Run the application and follow the interactive prompts:

```bash
$ go run main.go
Where are you traveling? Tokyo
How many days? 5
Start date (YYYY-MM-DD)? 2025-03-01
End date (YYYY-MM-DD)? 2025-03-05
Going with (friends/family/solo)? family
What type of trip (relaxation/devotional/adventure)? adventure
What are your interests? (e.g., food, history, outdoors) food,temples,nature
```

The application will:
1. Process your inputs
2. Call Google Gemini API to generate itinerary
3. Create a formatted markdown file (e.g., `tokyo_itinerary.md`)
4. Display the itinerary in the console

### Output Example

The generated markdown file includes:

```markdown
# Tokyo Trip Itinerary

**Trip Details:**
- **Destination:** Tokyo
- **Duration:** 5 days
- **Dates:** 2025-03-01 to 2025-03-05
- **Travel Type:** family travelers
- **Trip Style:** adventure
- **Interests:** food, temples, nature

---

## Itinerary

- Day 1: Arrival, Senso-ji Temple, dinner in Asakusa
- Day 2: Tsukiji Fish Market, teamLab Borderless, Shibuya Crossing
...
```

## Project Structure

```
itinerary-planner/
├── main.go           # Main application logic
├── .env              # Environment variables (not in git)
├── .gitignore        # Git ignore file
├── go.mod            # Go module definition
├── README.md         # This file
└── *.md              # Generated itinerary files
```

## API Integration

The application integrates with Google's Generative AI API:

- **Endpoint**: `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent`
- **Model**: `gemini-2.5-flash`
- **Max Tokens**: 1024

### API Usage Notes

- Free tier includes usage limits
- Check [Google AI Pricing](https://ai.google.dev/pricing) for current limits
- API key should be kept secure and never committed to version control

## Configuration

### Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `GOOGLE_API_KEY` | Yes | Your Google AI Studio API key |

### Customization

Edit prompts and parameters in `main.go`:
- `maxTokens`: Adjust response length
- `geminiModel`: Change AI model if needed
- Modify prompt template in `buildPrompt()` function

## Error Handling

The application handles common errors gracefully:

- Missing or invalid API key
- Network connectivity issues
- API rate limiting
- Invalid user input

Error messages guide you to fix configuration issues.

## Security

⚠️ **Important**: Never commit your `.env` file to version control

The `.gitignore` file includes `.env` to prevent accidental exposure. Always:

- Keep API keys private
- Use environment variables for sensitive data
- Rotate keys periodically
- Monitor API usage in Google Cloud Console

## Limitations (V0)

- Single destination planning only
- No budget estimation
- No real-time weather integration
- No restaurant/attraction verification
- CLI interface only (no web UI)
- No itinerary persistence/database

## Future Enhancements

- [ ] Web UI (React/Vue frontend)
- [ ] REST API endpoints
- [ ] Database persistence (SQLite/PostgreSQL)
- [ ] Google Places API integration for venue details
- [ ] PDF export functionality
- [ ] Multi-destination trip planning
- [ ] Weather API integration
- [ ] Cost breakdown and budgeting
- [ ] User accounts and saved itineraries
- [ ] Mobile app version






## Changelog

### V0 (Initial Release)
- Basic itinerary generation
- Single destination support
- Markdown output
- Environment-based configuration
- CLI interface
