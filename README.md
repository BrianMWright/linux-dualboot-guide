# 🧠 Emoji Translator App

This is a fun app that translates plain text into emojis based on keyword matching. It's built with React for the frontend and includes emoji data sourced from the [gemoji](https://github.com/github/gemoji) project.

---

## 🚀 Features

- 🌐 Translate words into emojis using a real emoji database
- 💬 Retains emojis already present in input
- 🧪 Includes unit tests for translation logic
- ⚙️ CLI script to update emoji data
- 🐍 Optional Python venv for backend tools (planned)

---

## 📁 Project Structure

```
emoji-translator/
├── public/                  # Static assets
│   └── index.html
├── src/
│   ├── data/                # Emoji JSON file
│   │   └── emojis.json
│   ├── utils/               # Translation logic & tests
│   │   ├── emojiTranslator.js
│   │   └── __tests__/
│   │       └── emojiTranslator.test.js
│   ├── App.js
│   ├── index.js
│   └── index.css
├── scripts/                 # Node.js utility scripts
│   └── fetchEmojis.js
├── venv/                    # Python virtual environment (excluded via .gitignore)
├── .gitignore
├── package.json
├── requirements.txt         # Python deps (if any)
├── tailwind.config.js
├── postcss.config.js
└── README.md
```

---

## 📦 Setup

### 🔧 Node.js

```bash
# Install dependencies
npm install

# Run the app
npm start

# Run tests
npm test
```

---

### 🐍 Python (optional)

Used for scripting, automation, or extended emoji handling.

```bash
# Create virtual env
python -m venv venv

# Activate it
source venv/bin/activate    # On Linux/macOS
venv\Scripts\activate       # On Windows

# Install dependencies
pip install -r requirements.txt
```

---

## 📄 License

MIT © 2025 Brian