# Bài tập 2: Tối ưu hóa chu kỳ Scrape

## Lỗi
Prometheus tốn nhiều CPU, RAM và liên tục cảnh báo overload.

## Nguyên nhân
`scrape_interval` và `evaluation_interval` đặt là `1s`, Prometheus phải thu thập và tính rule liên tục.

## Cách sửa
```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s
```

## Reload cấu hình
Cách 1: restart container
```bash
docker compose restart prometheus
```
Cách 2: gọi API (cần bật cờ `--web.enable-lifecycle`)
```bash
curl -X POST http://localhost:9090/-/reload
```

## Kết quả
Số lần scrape giảm 15 lần nên tải giảm. Grafana vẫn cập nhật dữ liệu mỗi 15 giây.

Kiểm tra cấu hình tại Status -> Configuration.