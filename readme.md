# 🎯 Event Management AI Planner

A sophisticated AI-powered event planning application built with Streamlit and CrewAI that automates venue booking, logistics coordination, and marketing campaign planning for your events.

## ✨ Features

- **Intelligent Venue Search**: AI agent finds and evaluates venues based on your requirements
- **Logistics Coordination**: Automated catering and equipment arrangement planning
- **Marketing Campaign Generation**: AI-driven marketing strategies with audience reach estimation
- **Interactive Web Interface**: User-friendly Streamlit dashboard
- **Structured Data Output**: JSON exports for venue details and marketing reports
- **Multi-Agent Coordination**: Specialized AI agents working together seamlessly

## 🚀 Quick Start

### Prerequisites

- Python 3.8+
- OpenAI API Key ([Get yours here](https://platform.openai.com/api-keys))
- Serper API Key ([Get yours here](https://serper.dev/api-key))

### Installation

1. **Clone or download the application files**

2. **Install required dependencies:**

```bash
pip install streamlit crewai crewai-tools pydantic
```

3. **Run the application:**

```bash
streamlit run app.py
```

4. **Access the web interface:**
   - Open your browser and navigate to `http://localhost:8501`

## 🔧 Configuration

### API Keys Setup

1. **OpenAI API Key**: Required for AI agent operations

   - Sign up at [OpenAI Platform](https://platform.openai.com/)
   - Generate an API key from your dashboard
   - Enter the key in the sidebar of the application

2. **Serper API Key**: Required for web search functionality
   - Sign up at [Serper.dev](https://serper.dev/)
   - Get your free API key
   - Enter the key in the sidebar of the application

## 📋 How to Use

### 1. Configure API Keys

- Enter your OpenAI and Serper API keys in the sidebar
- Both keys are required for the application to function

### 2. Fill Event Details

- **Event Topic**: Type of event (e.g., "Tech Conference", "Wedding Reception")
- **Event Description**: Detailed description of your event
- **City**: Location where the event will be held
- **Event Date**: Tentative date for the event
- **Expected Participants**: Number of expected attendees
- **Budget**: Total budget for the event in USD
- **Venue Type**: Preferred venue type (e.g., "Hotel", "Banquet Hall", "Outdoor")

### 3. Run the Planner

- Click the "🚀 Run Event Planner" button
- Watch as AI agents work to plan your event
- View results in the "📊 Results" tab

## 🤖 AI Agents

The application employs three specialized AI agents:

### 1. Venue Coordinator

- **Role**: Find and book suitable venues
- **Capabilities**:
  - Searches for venues in specified city
  - Evaluates capacity, availability, and budget fit
  - Provides structured venue recommendations

### 2. Logistics Manager

- **Role**: Handle catering and equipment logistics
- **Capabilities**:
  - Arranges catering for specified number of participants
  - Coordinates technical equipment (projectors, mics, stage setup)
  - Ensures all logistics are properly documented

### 3. Marketing Communications Agent

- **Role**: Create marketing campaigns
- **Capabilities**:
  - Develops multi-channel marketing strategies
  - Estimates audience reach
  - Suggests specific campaign channels (social media, radio, etc.)

## 📁 Output Files

The application generates structured outputs:

### Venue Details (`venue_details.json`)

```json
{
  "name": "Venue Name",
  "address": "Full Address",
  "capacity": 200,
  "booking_status": "Available"
}
```

### Marketing Report (`marketing_report.json`)

```json
{
  "summary": "Campaign overview",
  "campaigns": ["Facebook Ads", "Local Radio", "WhatsApp Groups"],
  "estimated_reach": 5000
}
```

## 🛠️ Technical Details

### Dependencies

- **Streamlit**: Web interface framework
- **CrewAI**: Multi-agent AI coordination framework
- **CrewAI Tools**: Web scraping and search capabilities
- **Pydantic**: Data validation and serialization
- **OpenAI**: LLM provider for AI agents
- **Serper**: Web search API

### Architecture

- **Multi-agent system**: Each agent specializes in specific event planning aspects
- **Task coordination**: Agents work collaboratively to achieve comprehensive planning
- **Structured outputs**: Pydantic models ensure consistent data formats
- **Web scraping**: Real-time venue and vendor information gathering

## 🔒 Security & Privacy

- API keys are handled securely through Streamlit's input widgets
- No API keys are stored permanently
- All data processing happens locally during the session

## 📝 Troubleshooting

### Common Issues

1. **"Please fill in all fields and provide both API keys"**

   - Ensure all form fields are completed
   - Verify both API keys are entered in the sidebar

2. **"Expected Participants must be greater than 0"**

   - Enter a valid positive number for participants

3. **"Budget must be greater than 0"**

   - Enter a valid positive number for budget

4. **Missing output files**
   - Check API key validity
   - Ensure stable internet connection
   - Verify API quotas haven't been exceeded

### API Limits

- OpenAI API has usage limits based on your plan
- Serper API provides free tier with request limits
- Monitor your API usage to avoid interruptions

## 🆘 Support

For issues related to:

- **CrewAI**: Check [CrewAI Documentation](https://docs.crewai.com/)
- **OpenAI API**: Visit [OpenAI Support](https://help.openai.com/)
- **Serper API**: Check [Serper Documentation](https://serper.dev/docs)

## 📄 License

This project is provided as-is for educational and personal use. Please ensure compliance with the terms of service of all integrated APIs (OpenAI, Serper).

## 🤝 Contributing

Feel free to fork, modify, and improve this application. Consider adding features like:

- Additional venue types
- More marketing channels
- Budget optimization algorithms
- Calendar integration
- Email notifications

---

**Happy Event Planning!** 🎉
