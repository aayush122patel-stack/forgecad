FROM cadquery/cadquery:latest

WORKDIR /app

COPY . .

RUN pip install -r requirements.txt

CMD gunicorn app:app --bind 0.0.0.0:$PORT