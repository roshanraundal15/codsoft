# CodSoft AI internship projects

Three small Flask apps from my AI internship at CodSoft, June 2025.

| Project | Folder | How it works |
| --- | --- | --- |
| Chatbot | `chatbot/` | Answers greetings and simple questions with rules, and sends everything else to Gemini |
| Tic-tac-toe | `tic_tac_toe/` | Play a friend, or an AI that uses the minimax algorithm |
| Face detection | `face_detection/` | Upload a photo and get it back with a box around each face, using OpenCV's SSD face detector |

## Run them

```bash
git clone https://github.com/roshanraundal15/codsoft.git
cd codsoft
pip install flask google-generativeai "opencv-python<5" numpy
```

Start one at a time, then open `http://localhost:5000`:

```bash
cd tic_tac_toe && python tic_tac_toe.py
cd face_detection && python app.py
cd chatbot && python chatbot.py
```

The chatbot needs a [Gemini API key](https://aistudio.google.com/apikey) in the `GEMINI_API_KEY` environment variable:

```bash
export GEMINI_API_KEY=your_key      # Windows: set GEMINI_API_KEY=your_key
```

The model name in `chatbot.py` also needs updating to a current one, such as `gemini-3.6-flash`, because Google [shut down Gemini 2.0 Flash in June 2026](https://ai.google.dev/gemini-api/docs/deprecations).

`face_detection/detect_faces.py` is a command line version that uses a Haar cascade: `python detect_faces.py photo.jpg`.

## Built with

Python, Flask, OpenCV, Gemini API, Tailwind CSS
