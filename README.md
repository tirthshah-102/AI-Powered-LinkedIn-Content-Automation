# 🤖 AI-Powered LinkedIn Post Generator (Private n8n Automation)

A private, automated **n8n workflow** designed to generate high-quality, professional, and authentic LinkedIn posts. The workflow is tailored specifically to your academic profile, technical projects, and current artificial intelligence trends. By integrating **Google Gemini** and the **Hacker News API**, it crafts engaging post drafts and delivers them directly to your personal **Telegram** account daily.

> [!IMPORTANT]
> **PROPRIETARY & PRIVATE USE ONLY**  
> This project is private and intended solely for personal branding automation. Do not distribute this workflow or its configuration files publicly, as they may expose structural details of your automation layout.

---

## 📋 Table of Contents
1. [Workflow Architecture](#-workflow-architecture)
2. [Detailed Node Analysis](#-detailed-node-analysis)
3. [Prerequisites & Account Setup](#-prerequisites--account-setup)
    * [n8n Environment](#1-n8n-environment)
    * [Google Gemini API Key](#2-google-gemini-api-key)
    * [Telegram Bot & Chat ID](#3-telegram-bot--chat-id)
4. [Step-by-Step Installation & Configuration](#-step-by-step-installation--configuration)
5. [Customization & Tuning Guide](#-customization--tuning-guide)
6. [Troubleshooting & Maintenance](#-troubleshooting--maintenance)

---

## 📊 Workflow Architecture

The automation is built on a linear pipeline where each node processes and passes data to the next:

```mermaid
graph TD
    A[Schedule Trigger <br> Daily at 7:01 AM] --> B[Profile Context <br> Set Node]
    B --> C[HTTP Request <br> Hacker News AI API]
    C --> D[AI Agent <br> Google Gemini Chat Model]
    D --> E[Telegram Send Message <br> Ready-to-Post Draft]
    
    style A fill:#4F46E5,stroke:#312E81,stroke-width:2px,color:#fff
    style B fill:#10B981,stroke:#065F46,stroke-width:2px,color:#fff
    style C fill:#3B82F6,stroke:#1E3A8A,stroke-width:2px,color:#fff
    style D fill:#8B5CF6,stroke:#4C1D95,stroke-width:2px,color:#fff
    style E fill:#06B6D4,stroke:#0891B2,stroke-width:2px,color:#fff
```

### 🖼️ Visual Architecture Diagram
![Workflow Architecture](./architecture.png)

### Execution Flow:
1. **Trigger**: The schedule node activates at 7:01 AM.
2. **Context Injection**: The `Profile Context` node loads your profile parameters (role, projects, skills).
3. **Trend Fetching**: The workflow fetches recent AI trends from Hacker News via API.
4. **AI Generation**: The AI Agent combines your profile details and the news trends, prompts Gemini, and generates a post adhering to strict style constraints.
5. **Dispatch**: The text is pushed immediately to your Telegram bot.

---

## 🔍 Detailed Node Analysis

### 1. `Schedule Trigger` (n8n-nodes-base.scheduleTrigger)
*   **Time Unit**: Daily
*   **Trigger Time**: `07:01 AM` (configured for local time setup of the n8n hosting environment).
*   **Purpose**: Initiates the execution early in the morning so you have draft suggestions ready before peak LinkedIn traffic hours.

### 2. `Profile Context` (n8n-nodes-base.set)
This node stores static variables that define your professional identity. These variables are referenced by the AI Agent prompt:
*   `role`: `Bsc Information Technology Student` (Establishes the perspective of the writer).
*   `goal`: `Grow Linkdin and build personal brand` (Directs the objective of the post).
*   `skills`: `Python, java, JavaScript, Node.js, Flutter, TensorFlow, Mongodb` (AI references these for topic selection).
*   `project`: `Pneumonia Detection, Step2Win, AI Legislative Analyzer` (Used to showcase real-world accomplishments).
*   `content_topics`: `AI, Machine Learning, Coding Journey, Projects` (Main themes).
*   `audience`: `Students, Recruiters, Developers` (Defines target reader personas).
*   `content_style`: `Professional, Educational` (Restricts tone).

### 3. `HTTP Request1` (n8n-nodes-base.httpRequest)
*   **Method**: `GET`
*   **URL**: `https://hn.algolia.com/api/v1/search_by_date?query=artificial+intelligence`
*   **Response Format**: `JSON`
*   **Purpose**: Retrieves the latest submissions on Hacker News containing the term "artificial intelligence", sorted by date. This serves as external knowledge, giving the AI access to very recent tech discussions.

### 4. `AI Agent` (@n8n/n8n-nodes-langchain.agent)
*   **Prompt Type**: Custom Defined Text Prompt
*   **Input Data**: Injects the outputs of `Profile Context` and `HTTP Request1`.
*   **Persona Instructions**:
    *   Acts as a LinkedIn content strategist.
    *   Speaks like a realistic Computer Science/IT student.
    *   Avoids motivational tropes ("cringe" culture) and corporate-speak.
    *   Ensures concise formatting with short paragraphs.
*   **Constraints**:
    *   Length: `120–170 words`
    *   Hook: Direct, strong opening line (no preamble).
    *   Call-to-Action (CTA): Ends with exactly one question to drive comments.
    *   Emojis: Maximum of 1 emoji.
    *   Hashtags: Maximum of 5 hashtags.

### 5. `Google Gemini Chat Model` (@n8n/n8n-nodes-langchain.lmChatGoogleGemini)
*   **Credential Name**: `googlePalmApi`
*   **Model**: Integrated Gemini LLM.
*   **Role**: Serves as the core logic engine under the AI Agent node to synthesize prompt parameters and produce the raw text response.

### 6. `Send a text message` (n8n-nodes-base.telegram)
*   **Method**: `sendMessage`
*   **Chat ID**: `2072584986` (configured in node parameter).
*   **Message Text**: `{{$json.output}}` (references the generated response from the AI Agent).
*   **Credential Name**: `telegramApi`

---

## 🔑 Prerequisites & Account Setup

Before deploying the workflow, you must set up external credentials and platforms:

### 1. n8n Environment
Ensure you have an active n8n instance running. This can be:
*   **n8n Desktop** (Local Windows application).
*   **n8n Cloud** (Hosted SaaS).
*   **Self-Hosted Docker** (Running on a VPS or home server).

### 2. Google Gemini API Key
To utilize the Gemini model, you need an API Key from Google AI Studio:
1. Visit [Google AI Studio](https://aistudio.google.com/).
2. Log in with your Google Account.
3. Click **Get API Key** in the sidebar.
4. Select **Create API Key** (choose a project or create a new one).
5. Copy the generated API Key. Keep this key completely secure.

### 3. Telegram Bot & Chat ID
To receive the posts directly on your phone/desktop:

#### A. Create a Telegram Bot:
1. Open Telegram and search for `@BotFather` (the official bot creation utility).
2. Start a chat and send the command `/newbot`.
3. Follow the prompts to give your bot a **Name** (e.g., `LinkedIn Drafts Bot`) and a **Username** ending in `bot` (e.g., `my_linkedin_drafts_bot`).
4. Copy the **HTTP API Token** provided by BotFather (looks like `1234567890:ABCdefGhIJKlmNoPQRsTUVwxyZ`).

#### B. Get Your Telegram Chat ID:
1. Search for `@userinfobot` or `@GetIdsBot` in Telegram.
2. Start a chat with the bot. It will immediately reply with your **Id** (a sequence of digits, e.g., `2072584986`).
3. Alternatively, search for your newly created bot in Telegram and click **Start** or send it a message (this is critical, otherwise the bot cannot message you).
4. Run the following in your web browser to check incoming messages and find your ID:
   `https://api.telegram.org/bot<YOUR_BOT_TOKEN>/getUpdates`
5. Locate the `"chat":{"id":...}` section in the JSON response.

---

## ⚙️ Step-by-Step Installation & Configuration

1. **Import the Workflow**:
    * Open your n8n workspace.
    * Click on **Workflows** -> **New Workflow** (or open an empty project).
    * Click the **Menu** (three dots in top right corner) -> **Import from File**.
    * Select [My workflow.json](./My%20workflow.json) from this directory.

2. **Configure Google Gemini Credentials**:
    * Locate the **Google Gemini Chat Model** node (under the AI Agent node).
    * Double-click the node to open its settings.
    * Under **Credential for Google Gemini(PaLM) API**, click the dropdown and select **Create New Credential**.
    * Paste your copied Google API Key into the **API Key** field and save the credentials.

3. **Configure Telegram Credentials & Chat ID**:
    * Locate the **Send a text message** (Telegram) node.
    * Double-click the node.
    * Under **Credential for Telegram API**, select **Create New Credential**.
    * Paste your Telegram Bot Token in the **Access Token** field and save.
    * In the parameters panel, update the **Chat ID** field with your personal Chat ID (e.g., replace `2072584986` with your own Chat ID).

4. **Verify Workflow & Test**:
    * Ensure your n8n environment is connected to the internet.
    * Click **Test Step** or **Test Workflow** in the n8n UI canvas.
    * Watch the execution flow. Within 5-15 seconds, you should receive a direct message on Telegram containing a drafted LinkedIn post.
    * Review the formatting.

5. **Activate Automation**:
    * Toggle the **Active** switch in the top-right corner of the n8n workflow canvas to **ON**.
    * The n8n background execution daemon will now trigger the workflow daily at exactly 7:01 AM.

---

## ✏️ Customization & Tuning Guide

### Profile & Content Updates
To keep the AI aligned with your growth, update the **Profile Context** node whenever you:
*   Learn a new language or tool (edit the `skills` field).
*   Launch a new project (edit the `project` field).
*   Change your academic or professional title (edit the `role` field).

### Adjusting Tone & Rules
If the AI output becomes repetitive or deviates from your style, double-click the **AI Agent** node and edit the prompt text:
*   **Word Limit**: Adjust the word count range (currently `120–170 words`) to change the typical post size.
*   **Formatting Rules**: You can modify the prompt to allow more emojis, request specific call-to-actions, or specify a list of forbidden keywords.

---

## 🛠️ Troubleshooting & Maintenance

### Issue 1: Telegram Node Returns `403 Forbidden` / Bot Doesn't Send Messages
*   **Cause**: The bot cannot initiate chats with users who haven't started a conversation first.
*   **Fix**: Search for your bot's username on Telegram and click the **Start** button at the bottom. Re-test the workflow.

### Issue 2: Gemini API Quota or API Key Errors
*   **Cause**: Invalid API key or your account has hit the free tier rate limits.
*   **Fix**: Check your API keys at [Google AI Studio](https://aistudio.google.com/). Ensure that your billing is in order if using pay-as-you-go, or check for platform-wide rate limits if using the free tier.

### Issue 3: Empty Hacker News Feeds or Timeouts
*   **Cause**: The Algolia Hacker News API might be experiencing downtime or rate-limiting your n8n server IP.
*   **Fix**: The workflow will still proceed, but the AI might rely on general tech training rather than active current news. You can add a retry rule to the HTTP node settings if this occurs frequently.
