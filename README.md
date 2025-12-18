# CrimeDetect - Starter Project

## Setup (local)
1. Create virtual env:
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

sql
Copy code

2. Start MongoDB (local):
docker run -d -p 27017:27017 --name mongo mongo:6

markdown
Copy code

3. Start server:
cd src/server
uvicorn api:app --reload --port 8000

css
Copy code

4. Start edge pipeline (sample video):
cd repo_root
python src/edge/capture.py --video tests/sample.mp4 --server http://localhost:8000

markdown
Copy code

5. Run frontend:
cd src/web/frontend
npm install
npm run dev

pgsql
Copy code

## Notes
- Update YOLO model path in `detector.py` to your fine-tuned weights.
- Replace activity recognition with a trained 3D CNN for production.
- Use WebSockets for real-time frontend updates.