<div align="center">

# OCP Laverie Assistant

**AI virtual assistant for the laundry technicians of OCP Group, Benguerir site**

![Next.js](https://img.shields.io/badge/Next.js%2015-0B1220?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React%2019-0B1220?style=flat-square&logo=react&logoColor=38BDF8)
![TypeScript](https://img.shields.io/badge/TypeScript-0B1220?style=flat-square&logo=typescript&logoColor=38BDF8)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-0B1220?style=flat-square&logo=tailwindcss&logoColor=38BDF8)
![Llama 3.1](https://img.shields.io/badge/Llama%203.1%208B-0B1220?style=flat-square&logo=meta&logoColor=2DD4BF)
![Groq](https://img.shields.io/badge/Groq%20API-0B1220?style=flat-square)

Internship project · OCP Group, Benguerir · Summer 2025

</div>

<img src="screenshots/home.png" alt="Home page of the OCP Laverie Assistant" width="100%">

## Context

I built this chatbot during my **initiation internship at OCP Group (Benguerir site)**, in the **IROC team** (Integrated Remote Operation Center).

**The problem:** when a machine breaks down in the laundry, technicians have to search through long manuals and procedures to find the right information.
**The solution:** an assistant that answers their questions in seconds, using the site's official documentation (manuals and procedures uploaded as PDF files).

## Features

| | Feature | What it does |
|---|---|---|
| 💬 | **Smart assistant** | Answers questions about the laundry services and equipment of OCP Benguerir |
| 📄 | **PDF analysis** | Upload manuals and procedures; their content is extracted and used to give precise answers |
| 🌍 | **Multilingual** | French, English and Arabic |
| 🕘 | **Conversation history** | Go back to previous conversations at any time |
| 🌗 | **Light / dark mode** | Comfortable to use in any environment |
| ⏱️ | **Available 24/7** | No waiting for an expert to be free |

<img src="screenshots/features.png" alt="The four main features: smart assistant, PDF upload, full history, 24/7 support" width="100%">

## Preview

**Chat with the assistant**

<img src="screenshots/conversation.png" alt="Conversation with the assistant, with recent conversations in the sidebar" width="100%">

**Code excerpt: file access API with path traversal protection**

<img src="screenshots/code.png" alt="TypeScript API route that serves uploaded PDF files and rejects invalid paths" width="100%">

## Tech stack

| Layer | Tools |
|---|---|
| Front-end | Next.js 15, React 19, TypeScript |
| UI | Tailwind CSS, shadcn/ui, Radix UI |
| Back-end | Next.js API Routes |
| AI | Llama 3.1 8B Instant through the Groq API |
| Documents | pdf-parse |
| Reliability | Error handling, secure file access, logging |

## My contribution

- Analyzed the needs of the IROC team
- Designed and built the conversational interface
- Integrated the language model and multilingual support
- Built the PDF upload and analysis module
- Added error handling and secured file access
- Ran performance tests and functional validation

## Next steps

- Cloud deployment with Docker / Kubernetes
- Internal database of past breakdowns and their solutions
- Connection to a ticketing system
- Mobile version for use in the field

## Source code

The source code is private (internship project). It is available on request.

---

**Aya Moumen** · Data Science student, ESTK, Cadi Ayyad University
[LinkedIn](https://www.linkedin.com/in/aya-moumen-4771372a3) · [ayamoumen493@gmail.com](mailto:ayamoumen493@gmail.com) · [GitHub profile](https://github.com/ayamoumen493-collab)
