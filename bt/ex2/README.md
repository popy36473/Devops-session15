# Bài tập 1: Sửa lỗi mất kết nối Grafana - Prometheus

## Lỗi
Toàn bộ dashboard báo "No data" sau khi khởi động lại docker-compose.

## Đọc log
```bash
docker compose logs grafana
```
Tìm các dòng lỗi kết nối tới `192.168.1.15:9090`.

## Nguyên nhân
`datasource.yml` hardcode IP `192.168.1.15`, IP của Prometheus đã đổi sau khi restart.

## Cách sửa
Đổi URL thành tên service:
```yaml
url: http://prometheus:9090
```
Docker có DNS nội bộ, tự phân giải tên `prometheus` ra đúng IP của container.

## Khởi động lại
```bash
docker compose restart grafana
```

## Kiểm tra
Vào Connections -> Data sources -> Prometheus -> Save & test, thấy báo thành công và dashboard có dữ liệu trở lại.