🎬 Smart B-Roll Inserter for UGC Videos
📌 Project Description

Smart B-Roll Inserter is an AI-powered system that automatically decides where and which B-roll clips should be inserted into a talking-head (A-roll) video.
The system analyzes the spoken content of the A-roll, semantically matches it with available B-roll clips, and generates a timeline plan describing optimal B-roll placements.
Optionally, it can render the final video while keeping the original A-roll audio intact.

The focus of this project is reasoning, semantic understanding, and system design, not cinematic video editing.

🎯 Key Objectives

Understand what is being said and when in an A-roll video

Understand what each B-roll clip represents

Use semantic similarity (AI embeddings) to match content

Generate a clear, explainable timeline plan

Optionally render the final video

🧠 How the System Works
1️⃣ A-Roll Understanding

The A-roll video is transcribed into text using speech-to-text

Each sentence includes start and end timestamps

This allows the system to know what is said at what time

2️⃣ B-Roll Understanding

Each B-roll clip is converted into a short text description

Descriptions are derived from filenames or metadata

This avoids heavy computer-vision models and keeps the system simple

3️⃣ Semantic Matching

Both A-roll sentences and B-roll descriptions are converted into vector embeddings

Cosine similarity is used to measure semantic relevance

Only meaningful matches above a threshold are selected

Rules prevent overuse of B-roll (minimum spacing, max count)

4️⃣ Timeline Planning

The system outputs a structured JSON timeline plan

Each B-roll insertion includes:

start time

duration

selected B-roll clip

confidence score

explanation for the decision

5️⃣ Optional Video Rendering

Uses video processing tools to overlay B-roll on A-roll

Original A-roll audio remains unchanged

Rendering is provided as a bonus feature

📂 Project Structure
smart-broll-inserter/
├── backend/        # Python backend logic
├── frontend/       # React frontend (Vite)
├── input/          # A-roll and B-roll videos
├── output/         # Timeline JSON & rendered video
└── README.md

🛠️ Technologies Used

Python – backend processing and AI logic

AI embeddings – semantic similarity matching

React + Vite – frontend interface

FastAPI – backend API

ffmpeg / MoviePy – optional video rendering

Git & GitHub – version control and submission

▶️ How to Run the Project
Backend
cd backend
python -m venv venv
venv\Scripts\activate        # Windows
pip install -r requirements.txt
setx OPENAI_API_KEY "your_api_key"
uvicorn api:app --reload

Frontend
cd frontend
npm install
npm run dev


Open in browser:

http://localhost:5173

📤 Output

output/timeline_plan.json → Primary required output

output/final_video.mp4 → Optional rendered video

⚖️ Design Decisions & Trade-Offs

Sentence-level timestamps provide enough precision without complexity

Semantic embeddings are more robust than keyword matching

B-roll insertions are intentionally limited to avoid distraction

Rendering is optional to prioritize reasoning quality over visuals

✅ Notes

This project is designed to demonstrate AI reasoning and system design

Works with any talking-head video and related B-roll clips

Easily extensible for future improvements
