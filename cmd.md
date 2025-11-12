# Flask Docker App - Code and Commands

## Code Files

### app.py
```python
from flask import Flask, render_template_string

app = Flask(__name__)

HTML_TEMPLATE = """<h1>Welcome to Flask + Docker!</h1>"""

@app.route('/')
def home():
    return render_template_string(HTML_TEMPLATE)

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

### requirements.txt
```
Flask==2.2.5
```

### Dockerfile
```
FROM python:3.9-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
EXPOSE 5000
CMD ["python", "app.py"]
```

## Commands

### Step 1: Create folder (already done)
```
mkdir flask-docker-app
cd flask-docker-app
```

### Step 2: Build Docker Image
```
docker build -t flask-docker-app .
```

### Step 3: Run the Container Locally
```
docker run -p 5000:5000 flask-docker-app
```

### Step 4: Login to Docker Hub
```
docker login
```
(Enter your Docker Hub username and password when prompted)

### Step 5: Tag Docker Image
```
docker tag flask-docker-app naveen4251/flask-docker-app:latest
```

### Step 6: Push Docker Image to Docker Hub
```
docker push naveen4251/flask-docker-app:latest
```

### Step 7: Pull & Run on Any Machine
```
docker pull naveen4251/flask-docker-app:latest
docker run -p 5050:5000 naveen4251/flask-docker-app:latest
```
Open browser at http://localhost:5050 → Should display your Flask web page.
