FROM python:3.11-slim

WORKDIR /app

# Thêm dos2unix để fix lỗi CRLF trên Windows
RUN apt-get update && apt-get install -y \
    gcc \
    default-libmysqlclient-dev \
    pkg-config \
    dos2unix \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt /app/requirements.txt
RUN pip install --no-cache-dir -r requirements.txt

COPY entrypoint.sh /app/entrypoint.sh

# Convert line ending + cấp quyền
RUN dos2unix /app/entrypoint.sh
RUN chmod +x /app/entrypoint.sh

COPY auth_service/ /app/

ENTRYPOINT ["/app/entrypoint.sh"]
CMD ["python", "manage.py", "runserver", "0.0.0.0:8012"]