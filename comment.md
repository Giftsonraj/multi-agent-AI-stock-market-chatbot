backend

cd "d:\Raj Global Ventures project\SV\spiderweb\backend"

python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env

.venv\Scripts\activate
python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000

fronend

cd "d:\Raj Global Ventures project\SV\spiderweb\frontend"

npm install

npm start