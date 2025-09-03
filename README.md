# ✈️ FlightAI Assistant
A comprehensive AI-powered airline booking assistant built with OpenAI's GPT-4, featuring intelligent flight search, booking management, visual destination inspiration, and audio feedback.
🌟 Features
**🤖 Intelligent Conversational AI**

Natural Language Processing: Powered by OpenAI's GPT-4 for understanding complex travel queries
Context Awareness: Maintains conversation history for personalized interactions
Multi-turn Conversations: Handles complex booking workflows seamlessly

**🔍 Flight Operations**

Smart Flight Search: Search flights by origin, destination, and dates
Dynamic Pricing: Real-time ticket price queries for multiple destinations
Date Validation: Intelligent travel date verification and suggestions
Booking Management: Complete flight booking with passenger details
Booking Status Tracking: Check and manage existing reservations

**🎨 Multimedia Experience**

AI-Generated Travel Images: DALL-E 3 powered destination imagery in vibrant pop-art style
Text-to-Speech: OpenAI TTS integration with natural voice responses
Interactive UI: Modern Gradio interface with dual-pane layout

**📊 Data Persistence**

Chat History: Automatic conversation logging with timestamps
Booking Storage: In-memory booking management system
Context Retention: Maintains conversation context across sessions

**🛠️ Technology Stack**

Backend: Python 3.8+
AI Models:

OpenAI GPT-4 (gpt-4o-mini)
DALL-E 3 for image generation
OpenAI TTS (Text-to-Speech)


**UI Framework: Gradio**

Audio Processing: pydub, AudioSegment
Image Processing: PIL (Pillow)
Environment Management: python-dotenv

**📋 Prerequisites**

Python 3.8 or higher
OpenAI API key with access to:

GPT models
DALL-E 3
Text-to-Speech API


FFmpeg (for audio processing)

🚀 Installation

Clone the repository
bashgit clone https://github.com/yourusername/flightai-assistant.git
cd flightai-assistant

Install required dependencies
bashpip install openai gradio python-dotenv pillow pydub

Install FFmpeg (for audio support)
bash# macOS
brew install ffmpeg

##### Ubuntu/Debian
sudo apt-get install ffmpeg

##### Windows
Download from https://ffmpeg.org/download.html

Set up environment variables
Create a .env file in the project root:
envOPENAI_API_KEY=your_openai_api_key_here

Run the application
bashpython airline_assistant.py


**💡 Usage Examples**

Flight Search & Booking
User: "Search flights from London to Paris on 2024-12-15"
Assistant: [Searches flights + generates Paris travel image + audio response]

User: "Book flight FA201 for John Smith, email john@example.com"
Assistant: [Books flight + provides confirmation + audio feedback]
Destination Inspiration
User: "Tell me about Tokyo and show me what it looks like"
Assistant: [Provides Tokyo info + generates AI travel image + audio response]
Travel Planning
User: "What are the available dates to Berlin in December 2024?"
Assistant: [Shows available travel dates + pricing information]

**🏗️ Architecture**
Core Components
Tool System

Flight Search Engine: Mock database with realistic flight data
Booking Engine: Complete reservation management
Date Validator: Smart date verification and suggestions
Price Calculator: Dynamic pricing across destinations
Image Generator: AI-powered destination imagery
Audio Engine: Text-to-speech conversion

**AI Integration**

OpenAI Function Calling: Seamless tool integration
Context Management: Conversation history and user preferences
Error Handling: Robust error recovery and user feedback

**User Interface**

Responsive Design: Modern Gradio-based interface
Multi-modal Output: Text, images, and audio responses
Interactive Controls: Submit buttons, clear functions, example prompts

**📁 Project Structure**
flightai-assistant/
│
├── airline_assistant.py      # Main application file
├── chat_history.txt         # Conversation logs (auto-generated)
├── temp_audio.wav          # Temporary audio files
├── .env                    # Environment variables
├── requirements.txt        # Python dependencies
└── README.md              # Project documentation
🔧 Configuration
Available Destinations

London ($799)
Paris ($899)
Tokyo ($1400)
Berlin ($499)
New York ($650)
Rome ($750)

Supported Features

✅ Flight search and booking
✅ Price inquiries
✅ Date validation
✅ Booking management
✅ AI-generated travel images
✅ Audio responses
✅ Chat history persistence

**🚧 Development**
Adding New Destinations

Update ticket_prices dictionary
Add flight data to flights_db
Test with sample queries

Extending Functionality
The tool system is modular and extensible. Add new tools by:

Creating the function implementation
Adding tool definition to tools array
Updating handle_tool_call() function

**🤝 Contributing**

Fork the repository
Create a feature branch (git checkout -b feature/amazing-feature)
Commit your changes (git commit -m 'Add amazing feature')
Push to the branch (git push origin feature/amazing-feature)
Open a Pull Request

**📝 License**
This project is licensed under the MIT License - see the LICENSE file for details.
🙏 Acknowledgments

OpenAI for providing the AI models and APIs
Gradio for the intuitive web interface framework
pydub community for audio processing capabilities

**📞 Support**
For support, email afolinks@outlook.com or create an issue on GitHub.
🔮 Roadmap

 Integration with real airline APIs
 Advanced seat selection and upgrades
 Multi-language support
 Mobile app development
 Integration with payment gateways
 Real-time flight tracking
 Hotel and car rental integration


**⭐ Star this repository if you found it helpful!**
Built with ❤️ using OpenAI GPT-4, DALL-E 3, and modern Python technologies.
