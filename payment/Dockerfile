FROM python:3.14 AS builder
WORKDIR /app
COPY ./payment-v4/requirements.txt ./
RUN pip install --prefix=/install -r requirements.txt



FROM python:3.14-alpine 
WORKDIR /app
EXPOSE 8080
RUN addgroup -S roboshop && adduser -S roboshop -G roboshop && \
    chown -R roboshop:roboshop /app
COPY --from=builder /install /usr/local
COPY ./payment-v4/*.py ./
user roboshop
CMD ["gunicorn", "--config", "gunicorn.conf.py", "--no-control-socket", "payment:app"]


# FROM python:3.14
# WORKDIR /app
# COPY ./payment-v4/*.py ./
# COPY ./payment-v4/requirements.txt ./
# RUN pip install -r requirements.txt
# CMD ["gunicorn", "--config", "gunicorn.conf.py", "--no-control-socket", "payment:app"]