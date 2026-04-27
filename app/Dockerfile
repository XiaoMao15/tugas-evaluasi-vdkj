FROM python:3.9-alpine
WORKDIR /app
RUN adduser -D bintanguser
USER bintanguser
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
CMD ["python", "app.py"]
