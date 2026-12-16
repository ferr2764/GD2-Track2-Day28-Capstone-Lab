## 3. Bảng service

Đo bằng `docker stats --no-stream` ngày 2026-12-16 (máy 15,7 GiB, Docker VM 10 GiB). **20 container đang chạy, chưa đủ 22**: còn thiếu Airflow (web, scheduler) của Trung Anh. `mcp-data` là bản thật của Trung Anh (PR #16).

| Container | Trạng thái | RAM đo | Giới hạn | Chủ |
|---|---|---|---|---|
| litellm | healthy | 1013 MiB | 2 GiB | Anh Tú |
| langfuse-web | healthy | 992 MiB | 3 GiB | Anh Tú |
| tei-embedding | healthy | 964 MiB | 2 GiB | Anh Tú |
| clickhouse | healthy | 331 MiB | 2 GiB | Anh Tú |
| langfuse-worker | healthy | 381 MiB | 1,5 GiB | Anh Tú |
| grafana | healthy | 112 MiB | 512 MiB | Anh Tú |
| prometheus | healthy | 69 MiB | 512 MiB | Anh Tú |
| qdrant | healthy | 49 MiB | 1 GiB | Anh Tú |
| mcp-knowledge | healthy | 52 MiB | 384 MiB | Anh Tú |
| redis | healthy | 11 MiB | 256 MiB | Anh Tú |
| kafka | healthy | 372 MiB | 1,2 GiB | Trung Anh |
| connect (Debezium) | healthy | 629 MiB | 1,3 GiB | Trung Anh |
| postgres | healthy | 127 MiB | 1 GiB | Trung Anh |
| minio | healthy | 120 MiB | 800 MiB | Trung Anh |
| pipeline | healthy | 85 MiB | — | Trung Anh |
| mcp-data | healthy | 64 MiB | 384 MiB | Trung Anh |
| agent-api | healthy | 118 MiB | 512 MiB | Hoàng |
| mcp-actions | healthy | 64 MiB | 384 MiB | Hoàng |
| research-agent | healthy | 78 MiB | 384 MiB | Hoàng |
| sandbox-runner | healthy | 47 MiB | 384 MiB | Hoàng |

**Tổng 20 container đo được ≈ 5,5 GiB** (5668 MiB), trong đó phần của Anh Tú (10 container) ≈ 4,0 GiB. Hạ `clickhouse` từ gợi ý 3 GiB xuống 2 GiB và dùng `infra/langfuse/clickhouse-low-mem.xml` để vừa laptop 16 GiB. Sau khi đặt `TOKENIZATION_WORKERS=2`, `tei-embedding` ổn định quanh 960 MiB.
