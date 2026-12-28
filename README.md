<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1e3a8a,100:7c3aed&height=190&section=header&text=Abdul%20Rehman&fontSize=56&fontColor=ffffff&fontAlignY=36&desc=AI%20Engineer%20%C2%B7%20Machine%20Learning%20%C2%B7%20Python%20Automation&descSize=18&descAlignY=58" alt="Abdul Rehman" width="100%" />

<a href="https://abdulrehmann-portfolio.vercel.app/"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3200&pause=900&color=7C3AED&center=true&vCenter=true&width=640&lines=I+build+LLM+apps+and+AI+agents;I+train+and+ship+deep+learning+models;I+automate+the+web+with+Selenium+%26+Playwright;Open+to+AI+%2F+ML+engineering+roles" alt="Typing intro" /></a>

<p>
<a href="https://abdulrehmann-portfolio.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-Visit_my_site-7C3AED?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
<a href="https://www.linkedin.com/in/abdulrehmaan/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:abdulrehman11403@gmail.com"><img src="https://img.shields.io/badge/Email-Say_hello-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

</div>

---

## 👋 About me

I'm an **AI engineer** with a background in data science and data analysis. I work across the full AI lifecycle: preparing data, training and evaluating models, integrating large language models, and shipping the result as reliable software and automations.

<table>
<tr>
<td width="50%" valign="top">

### 🧠 LLMs & AI agents
LLM apps, RAG and agents on the OpenAI, Anthropic and Gemini APIs, with grounded answers, streaming, tool use and privacy controls.

</td>
<td width="50%" valign="top">

### 📈 Machine & deep learning
Training, evaluating and tuning models with PyTorch, TensorFlow and scikit-learn, from classical ML to transfer learning.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 👁️ Computer vision
Video object segmentation research (with a research paper) and medical-image classification using contrastive learning, optical flow and attention.

</td>
<td width="50%" valign="top">

### 🤖 Python automation & data
Browser automation and scraping with **Selenium, Playwright, Scrapy, BeautifulSoup and Requests**, including end-to-end e-commerce checkout automation on major retail sites, workflow automation with n8n and FastAPI, and dashboards with pandas and Power BI.

</td>
</tr>
</table>

<div align="center">

**🌐 See everything in one place → [abdulrehmann-portfolio.vercel.app](https://abdulrehmann-portfolio.vercel.app/)**

</div>

---

## 🚀 Featured projects

### 🎥 VISE: Video Intelligence & Segmentation Engine
**[Repository](https://github.com/byabdulrehmann/Unsupervised-Video-Object-Segmentation)** · Final Year Project · Research paper

Finds and segments the main moving objects in a video **without labelled masks**. RGB frames and optical-flow maps run through two parallel encoders aligned with cross-modal contrastive learning, and an attention-guided decoder (CBAM) draws the mask. Evaluated on DAVIS 2016, FBMS and YouTube-Objects, and shipped as a web app for uploading videos and downloading results.

<p align="center"><img src="https://raw.githubusercontent.com/byabdulrehmann/Unsupervised-Video-Object-Segmentation/main/docs/vise-result.webp" alt="Three VISE screens: the homepage, the demo video picker and a white mask of two moving people" width="85%" /></p>

> **Skills:** Deep learning · Unsupervised learning · Contrastive learning · Optical flow (RAFT) · Attention modules · Benchmark evaluation · Research writing

### 🎙️ TradBot-I: Real-Time Voice AI Assistant
**[Repository](https://github.com/byabdulrehmann/TradBot-I)** · **[Watch the demo](https://github.com/byabdulrehmann/TradBot-I/blob/main/docs/jarvis-demo.mp4)**

A voice AI desktop assistant on the Gemini Live API that can hear, see, speak and control the computer on Windows, macOS and Linux. A holographic 3D face lip-syncs its replies, and a plugin system handles web search, files, apps, reminders and settings, with persistent memory, undo and a confirmation gate for risky actions.

<p align="center"><img src="https://raw.githubusercontent.com/byabdulrehmann/TradBot-I/main/docs/screenshot.png" alt="TradBot-I HUD" width="85%" /></p>

> **Skills:** AI agents · Real-time audio streaming · Tool calling · Desktop automation · Plugin architecture · Safety guardrails · Desktop UI

### 📊 AI Trading Journal
**[Showcase & screenshots](https://github.com/byabdulrehmann/jarvis-trading-journal)** · Source is private

A performance-analytics platform with an **LLM coach that answers only from the user's own records** and cites the trades behind each answer. Free to use: the coach can run **entirely in the browser** (WebGPU, no API key) or on the user's own free **Gemini or Groq** key, with Anthropic as an option and in-chat model switching. It keeps user-controlled memory and a privacy setting that decides exactly what reaches the model. Built secure: encrypted credentials, per-user data isolation and end-to-end tests.

<p align="center"><img src="https://raw.githubusercontent.com/byabdulrehmann/jarvis-trading-journal/main/screenshots/dashboard-light.png" alt="AI Trading Journal dashboard" width="85%" /></p>

> **Skills:** LLM integration · Grounded answers (RAG) · Data analytics · Full-stack development · Authentication & security · End-to-end testing (Playwright)

### 📈 Gold and FX Strategy Backtests
**[Repository](https://github.com/byabdulrehmann/Gold-fx-strategies)** · Python

Tests whether well-known trading rules still make money after costs. A 50/200 EWMA crossover on gold turned $1,000 into $1,431, while buying and holding made $1,924. None of the rules showed a reliable edge. Signals are shifted one day so no trade uses future prices, and automated tests check this.

| Test | Timeframe | Period |
|---|---|---|
| EWMA crossover on gold | Daily candles | January 2021 to December 2026 |
| Day trading gold, Asian and New York sessions | 15-minute candles | January 2021 to December 2026 |
| Trend and carry on gold and currencies | Daily prices, traded weekly | 2003 to 2026 |

<p align="center"><img src="https://raw.githubusercontent.com/byabdulrehmann/Gold-fx-strategies/main/results/replay.gif" alt="Replay of the gold crossover from 2021 to 2026, with each buy and sell marked and both balances below" width="85%" /></p>

<p align="center"><img src="https://raw.githubusercontent.com/byabdulrehmann/Gold-fx-strategies/main/results/sessions_trades.png" alt="Candlestick charts of one breakout trade in the Asian session and one in New York, with entry, stop and exit" width="85%" /></p>

> **Skills:** Backtesting · Time series analysis · Out-of-sample testing · Risk and cost modelling · pandas · Matplotlib · pytest

### 🏢 CodeDrop Labs Website
**[Live demo](https://codedroplabs.codedroplabs.workers.dev)**

An agency website with an animated hero, a server-validated contact form and an FAQ assistant.

> **Skills:** Responsive UI · Animation · Form validation · SEO · Deployment

---

## 🧩 Other work

| Project | What it does | Skills |
|---|---|---|
| **Web Automation Toolkit** | End-to-end e-commerce checkout automation on major US retail sites: multi-step purchase flows, session and cart handling, dynamic content, retries and high-volume order runs; plus price and stock monitors, login and form-filling bots, and scheduled data pulls | Selenium, Playwright, Scrapy, BeautifulSoup, Requests |
| **COVID-19 CT Scan Classification** | Classifies chest CT scans as COVID-19, pneumonia or healthy | Transfer learning, CNNs (ResNet, VGG16, EfficientNet) |
| **Sales Insights Dashboard** | Unifies Excel, SQL and API data to track revenue, customers and products | Data modelling, SQL, Power BI |
| **COVID-19 Global Dashboard** | Tracks cases, vaccinations and recoveries from live APIs | API integration, Plotly, Power BI |

---

## 🛠️ Tech stack

**AI, LLMs & machine learning**

<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" /> <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" alt="TensorFlow" /> <img src="https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white" alt="Keras" /> <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn" /> <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV" /> <img src="https://img.shields.io/badge/OpenAI_API-412991?style=flat-square&logo=openai&logoColor=white" alt="OpenAI API" /> <img src="https://img.shields.io/badge/Anthropic_API-191919?style=flat-square&logo=anthropic&logoColor=white" alt="Anthropic API" /> <img src="https://img.shields.io/badge/Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini API" /> <img src="https://img.shields.io/badge/NLTK-154F5B?style=flat-square&logo=python&logoColor=white" alt="NLTK" />

**Python automation & scraping**

<img src="https://img.shields.io/badge/Selenium-43B02A?style=flat-square&logo=selenium&logoColor=white" alt="Selenium" /> <img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white" alt="Playwright" /> <img src="https://img.shields.io/badge/Scrapy-60A839?style=flat-square&logo=scrapy&logoColor=white" alt="Scrapy" /> <img src="https://img.shields.io/badge/BeautifulSoup-3776AB?style=flat-square&logo=python&logoColor=white" alt="BeautifulSoup" /> <img src="https://img.shields.io/badge/Requests-3776AB?style=flat-square&logo=python&logoColor=white" alt="Requests" /> <img src="https://img.shields.io/badge/PyAutoGUI-3776AB?style=flat-square&logo=python&logoColor=white" alt="PyAutoGUI" /> <img src="https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white" alt="n8n" /> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" /> <img src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white" alt="Flask" /> <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit" />

**Data & analytics**

<img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="pandas" /> <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy" /> <img src="https://img.shields.io/badge/Matplotlib-11557C?style=flat-square&logo=python&logoColor=white" alt="Matplotlib" /> <img src="https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white" alt="Plotly" /> <img src="https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black" alt="Power BI" /> <img src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter" />

**Languages, web & tools**

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" /> <img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white" alt="SQL" /> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" /> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" /> <img src="https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white" alt="R" /> <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" /> <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" /> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" /> <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white" alt="Supabase" /> <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" /> <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux" /> <img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white" alt="Vercel" />

---

<div align="center">

### 💼 Open to AI engineering, ML and automation roles

<a href="https://abdulrehmann-portfolio.vercel.app/"><img src="https://img.shields.io/badge/View_my_portfolio-7C3AED?style=for-the-badge&logo=googlechrome&logoColor=white" alt="View my portfolio" /></a>
<a href="mailto:abdulrehman11403@gmail.com"><img src="https://img.shields.io/badge/Hire_me-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Hire me" /></a>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7c3aed,50:1e3a8a,100:0f172a&height=110&section=footer" alt="" width="100%" />

</div>
