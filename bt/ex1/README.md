# Bài tập 5: Debug App bằng Metrics

## Lỗi
Prometheus báo target DOWN, lỗi HTTP 404 khi gọi `/actuator/prometheus`.

## Nguyên nhân
`application.yml` chỉ expose `health,info`, chưa expose endpoint `prometheus`.

## Cách sửa
```yaml
management:
  endpoints:
    web:
      exposure:
        include: "health,info,prometheus"
```

## Build và chạy lại
```bash
./mvnw clean package
./mvnw spring-boot:run
```

## Kiểm tra
- Mở `http://localhost:8080/actuator/prometheus`, phải thấy dữ liệu dạng text, ví dụ `jvm_memory_used_bytes`.
- Trên Prometheus, vào Status -> Targets, target phải chuyển sang UP.