# Bài tập 4: Prometheus Service Discovery

## Vấn đề
Khai báo IP thủ công bằng `static_configs`, thêm server là phải sửa file và restart Prometheus.

## Cách sửa
- Thay `static_configs` bằng `file_sd_configs` trong `prometheus.yml`.
- Tạo `targets.json` chứa 2 IP với nhãn `env: production`.

## Áp dụng
Restart một lần để nhận cấu hình mới:
```bash
docker compose restart prometheus
```

## Kiểm tra
Vào Status -> Targets, thấy 2 target có nhãn `env="production"`.

Thêm một IP mới vào `targets.json` rồi lưu, Prometheus tự nhận mà không cần restart.