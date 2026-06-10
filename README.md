\# Flask DevOps App



A simple Flask application with Docker and GitHub Actions CI.



\## Run Locally



```bash

pip install -r requirements.txt

python app.py

```



\## Docker Build



```bash

docker build -t flask-app:v1 .

```



\## Docker Run



```bash

docker run -p 5000:5000 flask-app:v1

```



\## Version



1.0.0

