# 🤖 YouTube AI Auto Reply Automation Using n8n

### Turn YouTube Comments into Smart AI-Powered Conversations!

An intelligent YouTube automation project built with **n8n, AI Agent, Ollama (Llama 3.2), YouTube Data API, and Airtable**.

This workflow automatically collects YouTube comments, analyzes them using AI, generates friendly replies, saves comment information in Airtable, and publishes responses directly under their original comments.

The goal is simple: **Reduce repetitive manual work and make YouTube comment management easier and smarter!**

---

## 🚀 What Does This Project Do?

Imagine receiving multiple comments on your YouTube videos. Instead of manually reading and replying to every comment, this workflow handles the process automatically.

### ⚙️ How the Workflow Works

**1. 📥 Fetch YouTube Comments**

Connects to the YouTube Data API and retrieves comments from the connected YouTube channel.

**2. 🧩 Process Comment Data**

A JavaScript Code Node extracts important information:
- Comment ID
- Video ID
- Author Name
- Comment Text
- Published Date

**3. 🧠 AI-Powered Reply Generation**

An AI Agent powered by Ollama (Llama 3.2) analyzes each comment and generates a relevant, friendly, and natural response.

**4. ✅ Validate AI Replies**

An IF Node checks whether the generated reply is empty or contains valid text before continuing.

**5. 🗂️ Save Data in Airtable**

Stores important comment information and AI-generated replies in an Airtable database for easy organization and tracking.

**6. 💬 Publish Replies on YouTube**

An HTTP Request Node uses the YouTube Data API to publish the generated response under its original YouTube comment.

**7. ⏰ Scheduled Automation**

A Schedule Trigger allows the workflow to run automatically at the configured interval while the n8n instance is running.

---

## ✨ Key Features

- Automated YouTube comment collection
- AI-powered comment understanding
- Automatic reply generation
- Airtable database integration
- Automatic YouTube reply publishing
- Structured comment management
- Scheduled workflow execution
- Reduced repetitive manual tasks

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow Automation |
| YouTube Data API | Retrieve and publish comments |
| AI Agent | Understand comments and generate replies |
| Ollama | Run the AI model |
| Llama 3.2 | AI language model |
| Airtable | Store comment and reply data |
| JavaScript | Process comment information |
| HTTP Request | Communicate with YouTube API |

---

## 📸 Project Screenshots

The following screenshots demonstrate the workflow and its successful execution:

1. **Full Workflow** – Complete n8n automation structure.
2. **YouTube API Output** – Retrieved YouTube comments.
3. **Airtable Database** – Stored comments and AI-generated replies.
4. **YouTube Results** – Successfully published AI replies.
5. **AI Agent Output** – Three generated AI responses.

---

## 🎯 Project Results

Successfully tested the complete automation process:

- Retrieved YouTube comments.
- Processed comment information.
- Generated three AI-powered replies.
- Saved comment data in Airtable.
- Published replies successfully on YouTube.

---

## 💡 Why This Project Matters

Managing YouTube comments manually can take time, especially for active channels.

This project demonstrates how AI and automation can simplify repetitive tasks, organize comment data, and help content creators manage their communities more efficiently.

---

## 👨‍💻 Developer

**AI Automation Developer**

Specializing in:
- n8n Workflow Automation
- AI Agents and Integrations
- YouTube Automation
- Airtable Automation
- Business Process Automation

---

### ⭐ If You Find This Project Interesting

Explore the workflow, review the screenshots, and discover how AI-powered automation can make everyday tasks easier!

**Built with n8n + AI + YouTube API.**
