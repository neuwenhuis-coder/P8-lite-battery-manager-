# P8 Lite Battery Manager + Personal Offline AI

A lightweight offline AI system that learns your communication patterns, thinking style, and preferences. Runs entirely on your device with no internet required.

## Features

✨ **Offline AI Learning**
- Learns from your messages and documents
- Understands your unique communication style
- Adapts to your thinking patterns
- No data sent to external servers
- Privacy-first design

⚡ **Battery Manager** (P8 Lite compatible)
- Monitor device battery status
- Optimize power consumption

## Quick Installation

### Option 1: Pip Install (Recommended)
```bash
pip install -e .
```

### Option 2: From Source
```bash
git clone https://github.com/neuwenhuis-coder/P8-lite-battery-manager-.git
cd P8-lite-battery-manager-
pip install -r requirements.txt
```

## Usage

### 1. Train the AI with Your Communication Style

```python
from offline_ai import PersonalAI

# Initialize the AI
ai = PersonalAI(model_name="your_personal_ai")

# Train from text files
ai.train_from_file("your_messages.txt")
ai.train_from_file("your_documents.txt")

# Or add messages one by one
ai.learn_message("Your message here")
ai.learn_message("Another message that shows how you think")

# Save your trained model
ai.save_model()
```

### 2. Chat with Your Personal AI

```python
# Start a conversation
ai = PersonalAI.load_model("your_personal_ai")

while True:
    user_input = input("You: ")
    response = ai.generate_response(user_input)
    print(f"AI: {response}")
```

### 3. Analyze Your Thinking Patterns

```python
# Get insights about your communication style
insights = ai.analyze_personality()
print(insights)
# Output:
# - Favorite words and phrases
# - Common topics
# - Tone and sentiment patterns
# - Decision-making style
```

## Project Structure

```
.
├── offline_ai/
│   ├── __init__.py
│   ├── core.py              # Main AI engine
│   ├── trainer.py           # Training logic
│   ├── personality.py       # Personality analysis
│   └── models/              # Stored trained models
├── examples/
│   ├── train_ai.py
│   ├── chat_with_ai.py
│   └── analyze_style.py
├── sample_data/
│   └── sample_messages.txt  # Example training data
├── setup.py
├── requirements.txt
└── README.md
```

## What It Does

1. **Learns Your Style**: Analyzes vocabulary, sentence structure, topics, and tone
2. **Builds a Personal Model**: Creates a unique language model based on your communication
3. **Generates Responses**: Creates replies that match your thinking and communication style
4. **Adapts Over Time**: Improves as you provide more training data
5. **Maintains Privacy**: Everything stays on your device

## Requirements

- Python 3.8+
- numpy
- scikit-learn

## Configuration

Edit `config.json` to customize:

```json
{
  "model_type": "gpt2",
  "max_training_samples": 10000,
  "learning_rate": 0.0001,
  "batch_size": 8,
  "epochs": 3,
  "device": "cpu",
  "model_dir": "./offline_ai/models"
}
```

## Examples

See the `examples/` directory for:
- Training from your own data
- Running interactive chat
- Analyzing your communication patterns

## Privacy & Security

✅ **100% Offline** - No internet connection needed
✅ **Local Storage** - All data stored on your device
✅ **No Cloud** - No third-party servers
✅ **Your Data** - Complete control over training data

## Advanced Usage

### Fine-tune with Custom Parameters

```python
ai = PersonalAI(
    model_name="advanced_ai",
    learning_rate=0.00005,
    epochs=5,
    batch_size=16
)
```

### Export Your Communication Profile

```python
profile = ai.export_profile()
print(profile["vocabulary"])
print(profile["tone_analysis"])
print(profile["topic_distribution"])
```

## Contributing

Contributions welcome! Feel free to:
- Improve the AI model
- Add new personality analysis features
- Optimize for offline use

## License

MIT License - Use freely!

## Support

For issues or questions, open an issue on GitHub.
