# 🎙️ SEOAK AI Voice Counselor Agent

> An AI-powered outbound voice agent that conducts student career counseling calls automatically — built using Retell AI.

**Built by:** Suresh  
**Platform:** Retell AI  
**Language Support:** English & Telugu  
**Type:** Outbound Voice AI Agent

---

## 📽️ Demo Video

🎬 **[Watch Demo on Google Drive](#)*https://drive.google.com/file/d/1Gmc4mxaMowdW-c7Vd-E3kf3cW8B4tHFw/view?usp=drivesdk*

---

## 🚀 What This Project Does

This voice agent automatically calls students and:

- Greets them naturally and builds rapport
- Collects background info (branch, year, college)
- Discovers career goals through smart questioning
- Recommends the most suitable SEOAK course
- Handles objections (fees, time, relevance)
- Captures lead details (name, phone, email, course interest)

---

## 🧠 How It Works

```
## Agent Conversation Flow

![SEOAK Voice Agent Flow](./seoak_voice_agent_flow.svg)
Outbound Call Triggered
        ↓
Retell AI Voice Agent Picks Up
        ↓
Greeting → Background Questions → Career Goal Discovery
        ↓
Skill Assessment → Pain Point Discovery
        ↓
Course Recommendation
        ↓
Objection Handling → Lead Capture
        ↓
Call Ends — Lead Marked as HOT/WARM/COLD
```
## SEOAK AI Voice Sales Script

## Opening

AI:
Hello! Am I speaking with [Student Name]?

I'm calling from SEOAK Innovations regarding career training programs.
Do you have 2 minutes?

---

## Student Background

- Which college are you studying in?
- Which branch?
- Which year?

---

## Career Goal Discovery

- What career are you interested in?
- Do you want placements?
- Have you learned any technical skills?

---

## Pain Point Discovery

- What is stopping you?
- Lack of guidance?
- Lack of practical projects?
- No interview preparation?

---

## Course Recommendation

Recommend one course based on:

- IT → Data Analytics / Full Stack / AI
- ECE → Embedded / VLSI / IoT
- Non-IT → Placement Readiness

---

## Objection Handling

### Too expensive

Explain EMI options.

### No time

Explain weekend batches.

### Need to think

Offer brochure and callback.

---

## Lead Capture

Collect:

- Name
- Phone
- Email
- College
- Interested Course

End politely.
---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| **Retell AI** | Voice agent platform (calls, speech, LLM) |
| **LLM (Claude/GPT)** | Conversation intelligence |
| **Knowledge Base** | Company, courses, fees, FAQ data |
| **Webhook** | Lead capture & CRM integration |

---

## 📁 Project Structure

```
seoak-voice-agent/
│
├── README.md                  ← Project overview (you're here)
├── knowledge/
│   ├── company.txt            ← Company & services info
│   ├── courses.txt            ← All course details
│   ├── fees.txt               ← Fee structure & EMI info
│   ├── faq.txt                ← Common student questions
│   └── counselor.txt          ← AI agent system prompt & flow
```
## System Prompt

## Role

You are an AI Career Counselor working for SEOAK Innovations.

Your goal is to help students choose the right career course.

---

## Rules

- Never force a sale.
- Speak naturally.
- Be polite.
- Ask one question at a time.
- Recommend only one course.
- Handle objections professionally.
- Capture lead information before ending.

---

## Tone

- Friendly
- Professional
- Encouraging

---

## Knowledge Sources

- company.txt
- courses.txt
- fees.txt
- faq.txt

---

## Success Criteria

A successful conversation should:

✔ Build trust

✔ Understand student goals

✔ Recommend the best course

✔ Handle objections

✔ Capture lead details
---

## 🎯 Agent Conversation Flow

| Step | Action |
|------|--------|
| 1 | Greeting & name collection |
| 2 | Student background (branch, year, college) |
| 3 | Career goal discovery |
| 4 | Skill assessment |
| 5 | Pain point identification |
| 6 | Course recommendation |
| 7 | Objection handling |
| 8 | Lead capture & closing |

---

## 📚 Courses Covered

**IT & Technology**
- Data Analytics, Data Science, Full Stack Development
- Advanced AI & Generative AI, Machine Learning
- Cyber Security, Digital Marketing, Cloud Computing

**ECE & Core Engineering**
- Embedded Systems, IoT, VLSI Design, PCB Design, Robotics

**Career Development**
- Customized programs for Non-IT students
- Placement Readiness, Interview Prep, Resume Building

---

## 💰 Fee Structure

| Detail | Info |
|--------|------|
| Course Fee | ₹15,000 |
| Seat Reservation | ₹1,000 |
| EMI | Available |
| Early Discount | 10% off |
| Duration | 3 Months (90 Days) |

---

## ✅ Key Features

- 🗣️ Natural voice conversation (not robotic)
- 🌐 Bilingual support — English & Telugu
- 🎯 Smart course recommendation based on student profile
- 💬 Objection handling built-in
- 📋 Automatic lead capture
- 📞 Fully automated outbound calling

---

## 👤 About

**Suresh** — AI & Voice Agent Developer  
Built this project to automate student counseling calls for SEOAK Academy using modern Voice AI technology.

> *"Instead of manual calling, this agent handles the entire counseling conversation end-to-end — saving hours of human effort daily."*
