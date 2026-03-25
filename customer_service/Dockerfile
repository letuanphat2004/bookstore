FROM python:3.11-slim
WORKDIR /app

# Cài đặt các thư viện cần thiết, bao gồm dos2unix
RUN apt-get update && apt-get install -y gcc default-libmysqlclient-dev pkg-config dos2unix && rm -rf /var/lib/apt/lists/*

COPY requirements.txt /app/requirements.txt
RUN pip install --no-cache-dir -r requirements.txt

COPY entrypoint.sh /app/entrypoint.sh

# Chuyển đổi định dạng file entrypoint.sh sang chuẩn Linux và cấp quyền thực thi
RUN dos2unix /app/entrypoint.sh
RUN chmod +x /app/entrypoint.sh

COPY customer_service/ /app/
ENTRYPOINT ["/app/entrypoint.sh"]
CMD ["python", "manage.py", "runserver", "0.0.0.0:8003"]