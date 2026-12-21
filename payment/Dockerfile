FROM python:3.14
WORKDIR /app
COPY ./payment-v4/*.py ./
COPY ./payment-v4/requirements.txt ./
RUN pip install -r requirements.txt
CMD ["gunicorn", "--config", "gunicorn.conf.py", "--no-control-socket", "payment:app"]