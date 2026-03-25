FROM python:3.11-slim
WORKDIR /app

# Thêm dos2unix vào danh sách cài đặt
RUN apt-get update && apt-get install -y gcc default-libmysqlclient-dev pkg-config dos2unix && rm -rf /var/lib/apt/lists/*

COPY requirements.txt /app/requirements.txt
RUN pip install --no-cache-dir -r requirements.txt

COPY entrypoint.sh /app/entrypoint.sh

# Chạy dos2unix chuẩn hóa file từ Windows (CRLF) sang Linux (LF)
RUN dos2unix /app/entrypoint.sh
RUN chmod +x /app/entrypoint.sh

COPY comment_rate_service/ /app/
ENTRYPOINT ["/app/entrypoint.sh"]
CMD ["python", "manage.py", "runserver", "0.0.0.0:8010"]