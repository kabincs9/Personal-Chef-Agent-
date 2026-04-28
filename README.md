# 👨‍🍳 Personal Chef Agent | Module 1

**AI-Powered Sous-Chef** 🍳✨  
*Turns your fridge photos into delicious, personalized recipes in seconds.*

A smart multimodal agent that analyzes ingredients from images, understands your dietary preferences and restrictions, and generates creative, practical recipes with step-by-step cooking instructions.

## ✨ Project Overview

This intelligent Personal Chef Agent helps users make the most of ingredients they already have at home. It combines vision capabilities with LangChain’s powerful agent framework to deliver personalized recipe suggestions instantly.

## 🛠️ Tech Stack

- **LangChain** (Python)
- `create_agent` abstraction
- **OpenAI** + Multimodal Vision support
- Advanced Prompt Engineering & System Prompts
- Tool calling with Tavily search
- Short-term Memory management
- **uv** — Lightning-fast Python package manager
- Jupyter Lab & Jupyter Notebooks

## 🎯 Key Features

- Visual ingredient detection from fridge or pantry photos
- Personalized recipe generation based on available ingredients
- Custom chef personality through well-crafted system prompts
- Reliable tool usage and function calling
- Conversational memory for smooth interaction
- Streaming responses with rich markdown formatting

## 🚀 Key Learnings

- Building agents using LangChain’s modern `create_agent()` abstraction
- Designing effective System Prompts to control agent behavior
- Working with multimodal inputs (text + images)
- Integrating external tools seamlessly
- Managing memory in conversational agents
- Professional prompt engineering techniques

## 📸 Demo

The agent accepts a photo of your fridge and returns complete, practical recipes tailored to your preferences.

**Example:**  
User uploads an image and says:  
*"I’m vegetarian and want something spicy for dinner."*

→ Agent analyzes the image and suggests a tasty recipe using only the ingredients it can see.

## 📂 Project Structure

```bash
personal-chef-agent/
├── notebooks/              # Experimentation & development
├── src/
│   ├── agent.py            # Main agent configuration
│   ├── tools.py            # Tool definitions
│   └── prompts.py          # System & user prompts
├── pyproject.toml          # uv configuration
├── requirements.txt
└── README.md
🏅 Certificate
Student: Kabin Baniya
School: LangChain Academy
Course: Foundation: Introduction to LangChain - Python
Certificate ID: eht4iamrjm

Quick Start
Bashgit clone https://github.com/kabincs9/Personal-Chef-Agent-.git
cd personal-chef-agent

# Using uv (recommended)
uv sync
uv run jupyter lab
