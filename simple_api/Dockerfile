FROM python:3.8-bookworm

LABEL maintainer="votre-nom"

RUN apt-get update && apt-get install -y --no-install-recommends \
    libldap2-dev \
    libsasl2-dev \
    libssl-dev \
    && rm -rf /var/lib/apt/lists/*

COPY student_age.py /
COPY student_age.json /data/student_age.json

RUN pip install --no-cache-dir \
    werkzeug==1.0.1 \
    flask==1.1.2 \
    Jinja2==3.0.3 \
    MarkupSafe==2.0.1 \
    itsdangerous==2.0.1 \
    click==7.1.2 \
    flask_httpauth==4.1.0 \
    flask_simpleldap \
    python-dotenv==0.14.0

VOLUME [ "/data" ]
EXPOSE 5000

CMD [ "python", "./student_age.py" ]
