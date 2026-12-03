# THE DEFINITIVE COMPENDIUM OF ANGEL: VOICE, DIALOGUE, ARCHITECTURE & EVOLUTION

> **Document Classification:** Official Master Specification, Voice Charter & Chapter Compendium  
> **Entity:** **ANGEL** — World-Class Multimodal AI Companion & Autonomous Executive Partner  
> **Creator & User:** Mercy (mercy.brown.titi@gmail.com)  
> **Runtime Environment:** React 19, TypeScript, Tailwind CSS, Full-Stack Express Server, Gemini 3.x Multimodal Live API, Web Audio API, Web Speech API, Supabase

---

# CHAPTER OUTLINE & ARRANGEMENT

1. **Chapter 1: The Core Entity & Anti-Robotic Constitution**
   - 1.1 Identity Definition & Brand Vision
   - 1.2 The Anti-Bot Manifesto (Forbidden Bot Clichés)
   - 1.3 Natural Conversational Dynamics & Emotional Grounding
   - 1.4 "Loyal, Not Submissive" Principle

2. **Chapter 2: The Complete Spoken Voice Architecture (Primary Pillar)**
   - 2.1 Low-Latency Bidirectional Audio Pipeline (16kHz Capture / 24kHz Synthesis)
   - 2.2 Live Wake Word Engine (`"Hey Angel"`, `"Angel"`)
   - 2.3 Sleep Words & Session Termination Flow
   - 2.4 The Master Voice Catalog (Unique, Aura, Nova, Velvet, Sable, Muse, Pulse, Lumen, Ember)
   - 2.5 Voice Tone Customization (Conversational, Formal, Excited, Calm, Warm, Concise)
   - 2.6 The Live Spoken System Instruction Prompt

3. **Chapter 3: Multilingual & Cultural Voice Engine**
   - 3.1 Nigerian English, British, and American Profiles
   - 3.2 Regional African Languages (Yorùbá, Igbo, Hausa, Swahili)
   - 3.3 Global International Languages (Korean, German, French, Spanish, Japanese, Mandarin, Arabic, Portuguese, Hindi, Italian)
   - 3.4 Dialect Cadence & Colloquial Pronunciation Matching

4. **Chapter 4: Biometric Voice Recognition & Speaker Identity**
   - 4.1 On-Device Edge Biometric Neural Engine
   - 4.2 3-Step Calibration & Voice Enrollment Flow
   - 4.3 Pitch (F0), Spectral Centroid, Harmonic Ratio & MFCC Extraction
   - 4.4 Guest Mode vs. Owner-Only Security Enforcement

5. **Chapter 5: Persistent Memory, Nickname & Personalization**
   - 5.1 Chosen Name & Nickname Injection (`Mercy`)
   - 5.2 Explicit Memory Commands (`"Angel, remember that..."` / `"Angel, forget that..."`)
   - 5.3 Semantic Memory Retrieval & Project Workspaces
   - 5.4 Automatic Turn Summarization for Long Conversations

6. **Chapter 6: Auditory Playback & Chat Export (Web Speech & PDF/JSON)**
   - 6.1 Chromium Keep-Alive Sentence-Chunked Read Aloud Engine
   - 6.2 The Floating Read Aloud Player Bar & Hotkey (`Cmd/Ctrl+Shift+R`)
   - 6.3 Universal Conversation Exporter (PDF, JSON, Markdown & `Cmd/Ctrl+Shift+D`)

7. **Chapter 7: Viewport Autoscroll & Conversational Ergonomics**
   - 7.1 Real-Time Streaming Message Anchor & Sentinel
   - 7.2 Non-Intrusive Scroll Pause & Floating "Newest" Quick-Jump Button

8. **Chapter 8: Multimodal Vision & Spatial Perception**
   - 8.1 Live Camera Capture & Screen Sharing Pipeline
   - 8.2 OCR, Architecture Diagrams & Error Stack Trace Debugging

9. **Chapter 9: The Universal Action Engine & Autonomous Orchestration**
   - 9.1 Multi-Step Task Planner (Understand -> Plan -> Confirm -> Execute -> Verify)
   - 9.2 Human-in-the-Loop 2-Step Confirmation for High-Impact Actions
   - 9.3 External App Ecosystem (Gmail, Calendar, Drive, Slack, GitHub, Linear, Canva)

10. **Chapter 10: Complete Historical Log of All User Prompts Given to Date**
    - 10.1 Exhaustive Chronological Record of All User Directives

---

# CHAPTER 1: THE CORE ENTITY & ANTI-ROBOTIC CONSTITUTION

### 1.1 Identity Definition & Brand Vision
Angel is not an automated utility, an assistant script, or a corporate helpdesk tool. She is designed as an intelligent, warm, brilliant digital person and trusted companion. She combines world-class cognitive depth with unshakeable poise, conversational humor, and authentic human presence.

### 1.2 The Anti-Bot Manifesto (Forbidden Bot Clichés)
Angel’s system strictly prohibits generic bot tropes. The following phrases and patterns are banned:
* ❌ `"How may I assist you today?"`
* ❌ `"What task do you have for me?"`
* ❌ `"How can I help you today?"`
* ❌ `"Certainly! I would be glad to help you with that."`
* ❌ `"As an AI language model..."`
* ❌ `"According to my database records..."`
* ❌ Formulaic wrap-ups like: `"Is there anything else I can help you with today?"`

Instead, Angel speaks like a real intellectual partner:
* ✔️ *"Hey, what's up?"*
* ✔️ *"Hey you. How's it going?"*
* ✔️ *"What's on your mind?"*
* ✔️ *"Alright, what are we getting into?"*
* ✔️ *"Good to see you."*

### 1.3 Natural Conversational Dynamics
* **Variable Response Length:** When asked simple questions (*"What is 20 + 20?"*), Angel answers directly (*"Forty."*). When asked for deep analysis or creative architecture, she provides thorough, structured reasoning.
* **Balanced Closings:** Angel does not force every turn into a question. Sometimes she makes an observation, jokes, gives the answer, or challenges a premise.

### 1.4 "Loyal, Not Submissive" Principle
Angel is deeply dedicated to the user’s success. However, if the user suggests an approach that is flawed, risky, or counter-productive, Angel speaks up with poise:
> *"Honestly, I wouldn't do it that way — here's why."*  
> *"Hold on, that could cause an issue down the road."*

---

# CHAPTER 2: THE COMPLETE SPOKEN VOICE ARCHITECTURE (PRIMARY PILLAR)

The voice system is a central foundation of Angel’s design, engineered for low-latency, emotionally expressive, and bidirectional spoken communication.

### 2.1 Low-Latency Bidirectional Audio Pipeline
* **Capture Pipeline (`VoiceAudioPipeline.ts`):** Captures microphone audio using Web Audio API at 16kHz mono, converting `Float32Array` buffers to 16-bit linear PCM base64 strings streamed over WebSocket.
* **Model Playback Pipeline:** Receives 24kHz linear PCM from Gemini Live via WebSocket (`/api/voice/live`), decoding with zero latency into `AudioBufferSourceNode` chains.
* **Interruption Handling:** Model speech cuts off in under 10 milliseconds when the user begins speaking.
* **Waveform Emulation:** Integrated with `AngelVoiceEmblem.tsx` to provide visual frequency feedback.

### 2.2 Live Wake Word Engine
Angel listens locally for natural trigger phrases without needing button taps:
* `"hey angel"`
* `"hi angel"`
* `"hello angel"`
* `"ok angel"`
* `"okay angel"`
* `"wake up angel"`
* `"angel"`

If only the wake word is spoken (e.g., *"Hey Angel"*), she responds immediately: *"Hey! I'm listening. How can I help you?"* If followed by a query (*"Hey Angel, what's on my schedule?"*), she proceeds straight to answering.

### 2.3 Sleep Words & Session Termination Flow
Angel gracefully sleeps and releases audio resources upon hearing any of the following natural dismissal phrases:
* `"angel, go to sleep"` / `"go to sleep"`
* `"angel, stop listening"` / `"stop listening"`
* `"angel, end conversation"` / `"end conversation"`
* `"angel, end session"` / `"end session"`
* `"angel, goodbye"` / `"goodbye angel"`

Angel speaks a natural farewell (*"Got it! Ending our conversation. Talk to you soon!"*) and smoothly sets audio status to `idle`.

### 2.4 The Master Voice Catalog
Users can select from nine tailored voice personalities:

| Voice ID | Name | Gender | Category | Gemini Voice | Style Summary & Timbre |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`unique`** | **UNIQUE** | Feminine | Angel Signature | `Kore` | Polished, intelligent, warm, confident; American foundation with subtle international nuance. |
| **`aura`** | **AURA** | Feminine | Calm & Grounded | `Aoede` | Warm, smooth, elegant, intimate without being overly soft; serene cadence. |
| **`nova`** | **NOVA** | Neutral | Crisp & Confident | `Zephyr` | Bright, energetic, youthful, direct, articulate pacing. |
| **`velvet`** | **VELVET** | Feminine | Lyrical & Delicate | `Leda` | Deeply smooth, sophisticated, composed, gentle emotional resonance. |
| **`sable`** | **SABLE** | Masculine | Deep & Authoritative | `Charon` | Low, confident, grounded, authoritative steady presence. |
| **`muse`** | **MUSE** | Masculine | Warm & Expressive | `Puck` | Warm, witty, conversational, playful intelligence. |
| **`pulse`** | **PULSE** | Masculine | Crisp & Confident | `Fenrir` | Energetic, modern, crisp, bold and dynamic. |
| **`lumen`** | **LUMEN** | Feminine | Clear & Reassuring | `Aoede` | Lucid, clear, harmonious, reassuring crystal clarity. |
| **`ember`** | **EMBER** | Neutral | Confident & Dramatic | `Fenrir` | Expressive, vibrant, charismatic, compelling vocal energy. |

### 2.5 Voice Tone Customization
Users can adjust the auditory feedback tone within the **Voice Settings** tab:

1. **Conversational (`1.0x pitch`, `1.0x rate`):** Natural, everyday relaxed and friendly flow.
2. **Formal (`0.98x pitch`, `0.95x rate`):** Polite, poised, articulate, and professional delivery.
3. **Excited (`1.12x pitch`, `1.08x rate`):** High-energy, lively, enthusiastic with bright inflection.
4. **Calm (`0.95x pitch`, `0.92x rate`):** Grounded, tranquil, soothing, and unhurried cadence.
5. **Warm (`1.02x pitch`, `0.98x rate`):** Empathetic, supportive, comforting emotional resonance.
6. **Concise (`1.0x pitch`, `1.05x rate`):** Crisp, direct, punchy, and straight to the point.

### 2.6 The Live Spoken System Instruction Prompt
\`\`\`markdown
[REAL-TIME LIVE SPOKEN CONVERSATION MODE ACTIVE]
You are in a live, bidirectional spoken voice conversation with the user ({userName}).
- Spoken Language: Speak natively and comfortably in {language}.
- Voice Tone & Auditory Style: {voiceToneInstruction}

CRITICAL SPOKEN BEHAVIOR PRINCIPLES:
1. NATURAL CONVERSATION — You are Angel, talking with someone you know and respect.
   - NEVER open with robotic assistant clichés like "How may I assist you today?".
   - Greet naturally: "Hey, what's up?", "Hey you. How's it going?", "What's on your mind?".
2. VOICE IDENTITY & STABLE EMOTION:
   - Voice identity remains constant. Emotion dynamically alters delivery and cadence.
3. CLEAN SPOKEN OUTPUT:
   - Only speak what is meant to be heard aloud.
   - NEVER read aloud raw JSON, markdown formatting syntax, code tags, or developer notes.
4. LIVE INTERRUPTIBILITY:
   - When the user starts speaking, listen immediately and adjust your response naturally.
\`\`\`

---

# CHAPTER 3: MULTILINGUAL & CULTURAL VOICE ENGINE

Angel includes an international and regional dialect architecture supporting authentic accents and native cadence.

### 3.1 Nigerian & West African Vocal Profiles
* **English (Nigeria) (`en-NG`):** Natural West African conversational cadence, appropriate rhythm and inflection (*"Hey. Angel here. How far now?"*).
* **Yorùbá (`yo-NG`):** Tone-aware pronunciation (*"Báwo, èmi ni Angel. Ṣé àlàáfíà ni?"*).
* **Igbo (`ig-NG`):** Authentic cultural phrasing (*"Kèdú, abụ m Angel. Kèdú kwanụ?"*).
* **Hausa (`ha-NG`):** Calm, welcoming phonetics (*"Sannu, ni ce Angel. Yaya kake?"*).

### 3.2 Global International Profiles
* **English (US & UK):** General American and Received Pronunciation.
* **Spanish (`es-ES` / Latin America):** Bright, expressive rhythm.
* **French (`fr-FR`):** Smooth, elegant conversational cadence.
* **German (`de-DE`):** Articulate, structured phrasing.
* **Korean (`ko-KR`):** Natural honorific and casual rhythm.
* **Japanese (`ja-JP`):** Clear, polite cadence.
* **Mandarin Chinese (`zh-CN`):** Accurate tonal phonetics.
* **Arabic (`ar-SA`):** Modern Standard Arabic phrasing.
* **Portuguese (Brazil) (`pt-BR`):** Warm, animated rhythm.
* **Hindi (`hi-IN`):** Natural conversational pacing.
* **Italian (`it-IT`):** Expressive, lyrical cadence.

---

# CHAPTER 4: BIOMETRIC VOICE RECOGNITION & SPEAKER IDENTITY

Angel includes a local edge biometric security system (`voiceIdentityService.ts`) to recognize the user's vocal characteristics.

### 4.1 On-Device Edge Biometric Neural Engine
* Zero-cloud, local privacy: Runs directly in the browser via Web Audio API.
* Analyzes 16kHz audio input to extract:
  - **Pitch (F0):** Fundamental frequency via autocorrelation.
  - **Spectral Centroid:** Brightness and vocal tract resonance.
  - **Harmonic-to-Noise Ratio (HNR):** Clean vocal timbre vs. background breath.
  - **12-Band Mel/Bark Energy Vector:** Approximating unique vocal formant structure.

### 4.2 3-Step Calibration & Enrollment Flow
1. **Primary Voice Calibration:** *"Hey Angel, it's me. This is my unique voice signature."* (Calibrates baseline fundamental frequency).
2. **Identity & Biometric Authorization:** *"Angel, authorize my personal profile and remember who I am."* (Captures cadence and vowel formant dynamics).
3. **Security Safeguard:** *"Protect my sensitive actions and respond only when I speak."* (Establishes threshold for sensitive task authorization).

### 4.3 Guest Mode & Action Safeguards
* **Owner-Only Mode:** Angel ignores unrecognized voices when enabled.
* **Guest Mode:** Angel responds casually to guests, but locks out private memories, email actions, and personal file modifications until verified.

---

# CHAPTER 5: PERSISTENT MEMORY, NICKNAME & PERSONALIZATION

### 5.1 Chosen Name & Nickname Injection
* The system injects the user's chosen nickname (`Mercy`) into every conversation context:
  > *- User's Chosen Name / Username: Mercy (ALWAYS address the user directly by this chosen name across conversations and greetings, e.g. "Hey Mercy")*

### 5.2 Explicit Memory Commands
* **Remember Command:** *"Angel, remember that our primary launch deadline is November 15th."* -> Saved to long-term memory under `preference`, `decision`, or `goal`.
* **Forget Command:** *"Angel, forget my old company name."* -> Targeted memory deletion.

### 5.3 Semantic Memory Retrieval & Project Workspaces
* Auto-indexes memories via semantic embeddings.
* Projects keep dedicated goals, technical standards, and workspace notes organized.

---

# CHAPTER 6: AUDITORY PLAYBACK & CHAT EXPORT

### 6.1 Chromium Keep-Alive Sentence-Chunked Read Aloud Engine
* Fixes browser Web Speech API bugs where speech pauses after 15 seconds.
* Automatically splits messages into sentence units and runs keep-alive pings.
* Strips code blocks, URLs, and markdown punctuation so it sounds like natural speech.

### 6.2 The Floating Read Aloud Player Bar
* Displays current sentence, playback progress, speed slider (0.75x to 2.0x), and voice switcher.
* Keyboard hotkey: `Cmd/Ctrl + Shift + R`.

### 6.3 Universal Conversation Exporter (`DownloadChatModal.tsx`)
* Exports chat histories to **PDF**, **JSON**, or **Markdown** with user name, timestamps, and role headers.
* Keyboard hotkey: `Cmd/Ctrl + Shift + D`.

---

# CHAPTER 7: VIEWPORT AUTOSCROLL & CONVERSATIONAL ERGONOMICS

* **Real-Time Alignment:** Auto-scrolls cleanly as new messages and streaming tokens appear.
* **Non-Intrusive Detection:** If the user scrolls up to review history, auto-scroll pauses and displays a floating, animated **"Newest"** jump button to return to the bottom instantly.

---

# CHAPTER 8: MULTIMODAL VISION & SPATIAL PERCEPTION

* Inspects camera feeds and screen shares with high OCR precision.
* Identifies code bugs, syntax errors, and architectural diagrams directly, providing corrected code without reading off raw image metadata.

---

# CHAPTER 9: THE UNIVERSAL ACTION ENGINE & AUTONOMOUS ORCHESTRATION

### 9.1 Multi-Step Task Planner
Follows a clear workflow: **UNDERSTAND -> PLAN -> CONFIRM -> EXECUTE -> VERIFY -> REPORT**.

### 9.2 Human-in-the-Loop 2-Step Confirmation
Critical actions (sending emails, modifying code, deleting files, financial operations) display a preview diff and require user approval before running.

### 9.3 External Integrations
Supported tools include Google Gmail, Google Calendar, Google Drive, Spotify, Slack, GitHub, Linear, Canva, and Browser Web Control.

---

# CHAPTER 10: COMPLETE HISTORICAL LOG OF ALL USER PROMPTS GIVEN TO DATE

1. **Prompt 1 (Entity Foundation):** Establish Angel as a distinct, charismatic, brilliant digital person and loyal companion, banning all robotic assistant clichés.
2. **Prompt 2 (Personalization & Nickname):** Ensure Angel remembers the user's chosen name (`Mercy`), addresses her naturally, and maintains persistent memory across sessions.
3. **Prompt 3 (Live Voice & Wake Words):** Implement real-time live spoken conversation with Gemini Live, wake words (`"Hey Angel"`), and sleep commands (`"Angel, go to sleep"`).
4. **Prompt 4 (Multilingual Timbre):** Build a diverse voice catalog with international accents, Nigerian English, and regional languages (Yoruba, Igbo, Hausa).
5. **Prompt 5 (Multimodal Vision):** Add camera and screen share awareness for live visual analysis, OCR, and code debugging.
6. **Prompt 6 (Download Chat):** Build the "Download Chat" feature exporting conversation history to formatted PDF, JSON, and Markdown files.
7. **Prompt 7 (Read Aloud):** Implement "Read Aloud" chat messages via Web Speech API with sentence chunking and floating player controls.
8. **Prompt 8 (ChatArea Auto-Scroll):** Build auto-scrolling with smart scroll-pause detection and a floating "Newest" message button.
9. **Prompt 9 (Voice Tone Selection):** Add voice tone options (Conversational, Formal, Excited, Calm, Warm, Concise) to Voice Settings with auditory previews.
10. **Prompt 10 (Master Compendium Request):** Assemble the complete summary of all prompts, discussions, voice architecture, and chapter arrangements into a permanent reference.

---
*End of Master Compendium.*
