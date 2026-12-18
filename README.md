<p align="center">
  <img src="assets/header.svg" width="100%" alt="Ishmam Ahmed — Machine Learning · NLP · Computer Vision · Data Science"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/📍_Dhaka,_Bangladesh-0d1117?style=for-the-badge" alt="Dhaka, Bangladesh"/>
  <img src="https://img.shields.io/badge/🎓_East_West_University-0d1117?style=for-the-badge" alt="East West University"/>
  <img src="https://img.shields.io/badge/🏆_Dean's_List-0d1117?style=for-the-badge" alt="Dean's List"/>
  <img src="https://img.shields.io/badge/🎖️_100%25_Merit_Scholarship-7c3aed?style=for-the-badge" alt="100% Merit Scholarship"/>
</p>

<p align="center">
  <img src="assets/terminal.svg" width="92%" alt="Terminal: whoami — Ishmam Ahmed, CSE undergrad (Data Science) at East West University; focus: machine learning, NLP, computer vision, data analysis; goal: AI/ML Engineer"/>
</p>

<img src="assets/divider.svg" width="100%" alt=""/>

## 👋 In short

I'm a Data Science student who builds machine learning and data projects end to end: clean the data, test the model honestly against baselines, then ship it as something you can open and use. **All 10 projects below have a live link**, and most of the ML ones run entirely in your browser.

<img src="assets/divider.svg" width="100%" alt=""/>

## 🚀 Featured projects

### Machine learning &amp; data science

| Project | What it is | Stack |
|---|---|---|
| ✍️ [**Likhi: Banglish → Bangla**](https://github.com/Ishmam0Ahmed/likhi-bangla-transliteration) · [live demo](https://ishmam0ahmed.github.io/likhi-bangla-transliteration/) | Transliteration engine: a character-level Transformer (2.2M params) plus a Kneser-Ney bigram language model, decoded with Viterbi over sentence context. **19.8% sentence WER** on Google's Dakshina test set (rules: 62.7%). Runs fully in the browser as int8 weights in a Web Worker | PyTorch, JavaScript |
| 🌡️ [**Bangladesh Climate Trends**](https://github.com/Ishmam0Ahmed/bangladesh-climate-trends) · [live report](https://ishmam0ahmed.github.io/bangladesh-climate-trends/) | How fast is Bangladesh warming? 20,496 monthly records from 32 BMD weather stations (1948–2013): cleaning that flags filled-in values, Theil–Sen and Mann–Kendall trend tests, and a fixed-effects panel regression. Monthly highs rose **0.23 °C per decade (about 1.2 °C since 1961)**; the pipeline is unit-tested and re-run in CI | Python, pandas, statsmodels |
| 🧬 [**OSCC Attention-CNN Ensemble**](https://github.com/Ishmam0Ahmed/oscc-attention-cnn-ensemble) · [live results](https://ishmam0ahmed.github.io/oscc-attention-cnn-ensemble/) | Oral cancer detection from histopathology images: **94.31% accuracy, 100% sensitivity**, with Grad-CAM explainability (with Hasnat Abdullah) | PyTorch |
| 🌫️ [**Bangladesh Air Quality Forecast**](https://github.com/Ishmam0Ahmed/bangladesh-air-quality-forecast) · [live demo](https://ishmam0ahmed.github.io/bangladesh-air-quality-forecast/) | Live PM2.5 for 8 cities with a 24-hour forecast from ridge regression models that train in the browser, backtested against baselines on every load | JavaScript, GitHub Actions |
| 🗣️ [**G2P: RNNs vs Attention vs Transformers**](https://github.com/Ishmam0Ahmed/g2p-cmudict-rnn-attention-transformer) · [live demo](https://ishmam0ahmed.github.io/g2p-cmudict-rnn-attention-transformer/) | Spelling-to-pronunciation on CMUdict: 5 seq2seq models × 7 training sizes (70 runs). Attention cuts word error by **21 points** with 1k training words; best **28.1% WER / 7.3% PER** on unseen words | PyTorch |

### Software &amp; systems

| Project | What it is | Stack |
|---|---|---|
| 💸 [**XpenceX**](https://github.com/Ishmam0Ahmed/XpenceX-AI-Powered-Expense-Tracker) · [live demo](https://xpence-x-ai-powered-expense-tracker.vercel.app) | AI expense tracker with voice input, receipt scanning and a Gemini assistant | React, TypeScript, Firebase, Gemini |
| 📚 [**EWU Library Management System**](https://github.com/Ishmam0Ahmed/EWU-Library-Management-System) · [live demo](https://ishmam0ahmed.github.io/EWU-Library-Management-System/) | Role-based library system with loans, reservations and fines, running live on PHP compiled to WebAssembly | PHP, MySQL, WebAssembly |
| 🌐 [**GreenTech Enterprise Network**](https://github.com/Ishmam0Ahmed/Greentech-enterprise-network) · [trace a packet](https://ishmam0ahmed.github.io/Greentech-enterprise-network/) | Two-building enterprise network: VLSM, RIPv2, centralized DHCP/DNS/Email and PAT | Cisco Packet Tracer |
| 🚆 [**Train Ticket Reservation System**](https://github.com/Ishmam0Ahmed/train-ticket-reservation-system) · [run it](https://ishmam0ahmed.github.io/train-ticket-reservation-system/) | Console booking system built on linked lists, stacks and queues, compiled to WebAssembly so it runs in the browser | C++, WebAssembly |
| 🪑 [**3D Lamp &amp; Stool in AutoCAD**](https://github.com/Ishmam0Ahmed/autocad-3d-lamp-and-stool) · [project page](https://ishmam0ahmed.github.io/autocad-3d-lamp-and-stool/) | Table lamp and stool built as 3D solids to dimensioned specs: extrude, revolve, Boolean operations, ROTATE3D assembly, materials and rendering | AutoCAD |

<img src="assets/divider.svg" width="100%" alt=""/>

## ⚡ Right now

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>🤖 Machine Learning</h3>
      <sub><code>CSE475</code></sub><br><br>
      <a href="https://github.com/Ishmam0Ahmed/g2p-cmudict-rnn-attention-transformer"><b>Grapheme-to-phoneme (G2P)</b></a> mini project: five seq2seq models across seven training sizes on CMUdict, which I'm developing into a research paper.
    </td>
    <td width="33%" valign="top">
      <h3>🌱 Green Computing</h3>
      <sub><code>CSE407</code></sub><br><br>
      Group research paper: <i>Green AI: A Comparative Study of Energy Consumption and Carbon Emissions Across Machine Learning Models</i>.
    </td>
    <td width="33%" valign="top">
      <h3>🔬 Capstone</h3>
      <sub><code>Final year</code></sub><br><br>
      Computer vision for reading <b>antibiotic-susceptibility test (AST)</b> plate images.
    </td>
  </tr>
</table>

<img src="assets/divider.svg" width="100%" alt=""/>

## 🧰 Tech stack

<table>
  <tr>
    <td><b>Machine learning</b></td>
    <td><img src="https://skillicons.dev/icons?i=py,pytorch,tensorflow,sklearn,opencv" alt="Python, PyTorch, TensorFlow, scikit-learn, OpenCV"/></td>
  </tr>
  <tr>
    <td><b>Data analysis</b></td>
    <td>
      <img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas"/>
      <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy"/>
      <img src="https://img.shields.io/badge/statsmodels-4051b5?style=for-the-badge" alt="statsmodels"/>
      <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter"/>
    </td>
  </tr>
  <tr>
    <td><b>Web &amp; apps</b></td>
    <td><img src="https://skillicons.dev/icons?i=js,ts,react,vite,tailwind,firebase,php,mysql,html,css" alt="JavaScript, TypeScript, React, Vite, Tailwind CSS, Firebase, PHP, MySQL, HTML, CSS"/></td>
  </tr>
  <tr>
    <td><b>Systems &amp; tools</b></td>
    <td><img src="https://skillicons.dev/icons?i=c,cpp,linux,git,github,githubactions,vercel,vscode" alt="C, C++, Linux, Git, GitHub, GitHub Actions, Vercel, VS Code"/></td>
  </tr>
</table>

<img src="assets/divider.svg" width="100%" alt=""/>

## 🎓 Education

**B.Sc. in Computer Science and Engineering** (Data Science major) · East West University, Dhaka · 2023 – 2027 (expected)

- 🎖️ **Medha Lalon Scholarship** recipient throughout my degree
- 🏆 **Dean's List** and a **100% Merit Scholarship** (Spring 2026)

<details>
<summary><b>Relevant coursework</b> (click to expand)</summary>
<br>

| Area | Courses |
|---|---|
| 🤖 **AI, ML & data** | Artificial Intelligence · Digital Image Processing · Statistics for Data Science · Statistics and Probability · Linear Algebra · Machine Learning *(in progress)* |
| 🧮 **Core CS** | Structured Programming · Object-Oriented Programming · Data Structures · Algorithms · Discrete Mathematics |
| 🖥️ **Systems** | Operating Systems · Computer Architecture · Digital Logic Design · Data Communications · Computer Networks |
| 🛠️ **Software & databases** | Database Systems · Software Engineering · Information System Analysis and Design |
| 🌱 **Sustainable computing** | Green Computing *(in progress)* |

</details>

<img src="assets/divider.svg" width="100%" alt=""/>

<!-- Add contact links here, e.g. [LinkedIn](https://www.linkedin.com/in/your-id) · [Email](mailto:you@example.com) -->
