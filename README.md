# 🎭 AI Meme Generator Agent

An intelligent AI-powered meme generator that automatically creates memes using browser automation and multiple AI models.

## ✨ Features

- **🤖 Multi-AI Support**: Choose between Claude, Deepseek, or OpenAI models
- **🌐 Browser Automation**: Automatically navigates to ImgFlip.com to create memes
- **🎯 Smart Template Selection**: AI finds the perfect meme template for your concept
- **💬 Intelligent Captions**: Generates witty, contextually appropriate text
- **🖼️ Instant Results**: Returns direct links to your generated memes
- **🔒 Secure**: Password-protected API key inputs for all models

## 🚀 Quick Start

### 1. Install Dependencies
```bash
pip install -r requirements.txt
```

### 2. Install Playwright Browsers
```bash
playwright install
```

### 3. Get API Keys
- **OpenAI**: Visit [OpenAI Platform](https://platform.openai.com/api-keys)
- **Claude**: Visit [Anthropic Console](https://console.anthropic.com/)
- **Deepseek**: Visit [Deepseek Platform](https://platform.deepseek.com/)

### 4. Run the App
```bash
streamlit run ai_meme_generator_agent.py
```

### 5. Open in Browser
- The app will automatically open at `http://localhost:8501`
- Select your preferred AI model
- Enter your API key
- Describe your meme idea and watch the magic happen!

## 🎯 How to Use

1. **Select AI Model**: Choose between Claude, Deepseek, or OpenAI
2. **Enter API Key**: Provide your API key for the selected model
3. **Describe Meme**: Tell the AI what kind of meme you want (e.g., "explaining health issues")
4. **Generate Meme**: Click "Generate Meme 🚀" and watch the AI work
5. **Get Results**: Receive your meme with direct ImgFlip links

## 🏗️ How It Works

1. **AI Analysis**: The selected AI model understands your meme concept
2. **Browser Navigation**: Automatically opens ImgFlip.com
3. **Template Search**: Finds the most appropriate meme template
4. **Caption Generation**: Creates witty, relevant text for the meme
5. **Meme Creation**: Combines template and captions to create the final meme
6. **Result Delivery**: Returns the completed meme with direct links

## 🔧 Supported AI Models

### **Claude (Anthropic)**
- **Best for**: Creative, nuanced meme concepts
- **Strengths**: Understanding context, humor, and cultural references

### **Deepseek**
- **Best for**: Technical or educational memes
- **Strengths**: Factual accuracy and logical reasoning

### **OpenAI (GPT-4)**
- **Best for**: General meme generation
- **Strengths**: Versatility and creative expression

## 🐛 Troubleshooting

### **Browser Issues**
- **Install Playwright**: Run `playwright install` after installing requirements
- **Browser Crashes**: The app automatically handles browser restarts

### **API Key Issues**
- **Invalid Key**: Verify your API key is correct and has sufficient credits
- **Rate Limits**: Some models have usage limits - check your account status

### **Generation Failures**
- **Template Not Found**: Try rephrasing your meme concept
- **Network Issues**: Check your internet connection and try again

## 📁 File Structure

```
ai_meme_generator_agent/
├── ai_meme_generator_agent.py    # Main application file
├── requirements.txt               # Python dependencies
└── README.md                     # This file
```

## 🎨 Customization

- **Change Meme Site**: Modify the code to use different meme creation platforms
- **Add AI Models**: Extend support for additional AI providers
- **Custom Templates**: Add your own meme template collection
- **UI Themes**: Customize the Streamlit appearance

## 🔒 Security Notes

- API keys are stored securely in password fields
- No keys are logged or stored permanently
- Browser automation runs locally on your machine
- All processing happens in your environment

## 🤝 Contributing

Feel free to enhance this meme generator with new features, better AI models, or improved browser automation!

## 📄 License

This project is open source and available under the MIT License.

---

**🎭 Ready to create some hilarious memes? Start the app and let your creativity flow!**