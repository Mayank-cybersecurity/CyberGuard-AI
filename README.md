# CyberGuard AI

An AI-assisted Phishing Message, Suspicious Link, and Social Engineering Threat Detector built for a Prompt Engineering practical project.

## What It Does
- Analyzes suspicious emails, SMS messages, and URLs for phishing indicators and urgency triggers.
- Flags unencrypted `HTTP` links and shortened URLs commonly used to mask destination addresses.
- Categorizes input into **High Risk**, **Medium Risk**, or **Low Risk** with actionable safety guidance.

## How It Was Built
- Developed with AI assistance using structured prompt engineering for UI layout, threat heuristic logic, and risk scoring.
- Built as a single-file web application (`index.html`) using HTML, CSS, and vanilla JavaScript so it runs immediately in any browser without complex setup.

## How AI Was Implemented
- Prompt engineering was used to design clear classification rules, risk confidence scoring, and user-friendly security recommendations.
- Designed so it can also be connected to a live LLM API (such as Gemini) for deeper contextual threat analysis.