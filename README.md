# N47-Monitoring

# N4.7 – Server Monitoring System

Hệ thống giám sát máy chủ và dịch vụ được xây dựng trong môi trường thử nghiệm (Lab/PoC), sử dụng Docker Compose để triển khai và quản lý các thành phần giám sát.

Hệ thống sử dụng Prometheus để thu thập, lưu trữ và truy vấn metrics; Node Exporter để cung cấp các chỉ số tài nguyên hệ thống; Grafana để trực quan hóa dữ liệu thông qua dashboard. Các thành phần mở rộng như Blackbox Exporter và Alertmanager có thể được tích hợp theo nhu cầu của từng giai đoạn triển khai.

Dự án hướng đến xây dựng một môi trường giám sát tập trung, hỗ trợ theo dõi tình trạng tài nguyên, phát hiện bất thường, mô phỏng sự cố và đánh giá khả năng phát hiện cảnh báo.

---

## 1. Mục tiêu

- Triển khai môi trường giám sát bằng Docker Compose.
- Xây dựng và quản lý các container phục vụ hệ thống monitoring.
- Thu thập metrics CPU, RAM, Disk, Network và trạng thái hoạt động của các target thông qua exporter.
- Sử dụng Prometheus để thu thập, lưu trữ và truy vấn metrics.
- Sử dụng Grafana để xây dựng dashboard giám sát tập trung.
- Chuẩn bị môi trường triển khai các dịch vụ thử nghiệm phục vụ kiểm tra trạng thái hoạt động.
- Làm nền tảng để phát triển luật cảnh báo, mô phỏng sự cố và kiểm thử hệ thống ở các giai đoạn tiếp theo.
- Đảm bảo hệ thống có thể khởi chạy, dừng và triển khai lại bằng Docker Compose.

## 2. Công nghệ sử dụng

| Công nghệ | Phiên bản dự kiến | Vai trò |
|---|---|---|
| Windows 10/11 | Theo môi trường máy tính | Hệ điều hành triển khai |
| Docker Desktop | Phiên bản phù hợp | Quản lý và chạy container |
| Docker Compose | V2 | Khai báo và quản lý các dịch vụ |
| Prometheus | v3.5.0 | Thu thập, lưu trữ và truy vấn metrics |
| Node Exporter | v1.9.1 | Cung cấp metrics hệ điều hành Linux |
| Grafana | v12.1.0 | Trực quan hóa metrics qua dashboard |
| Visual Studio Code | Phiên bản phù hợp | Chỉnh sửa cấu hình và mã nguồn |
| Web Browser | Phiên bản hiện đại | Truy cập giao diện giám sát |

**Các thành phần mở rộng:**

| Thành phần | Vai trò | Trạng thái |
|---|---|---|
| Blackbox Exporter | Kiểm tra trạng thái endpoint HTTP/HTTPS/TCP | Tùy chọn theo phạm vi triển khai |
| Alertmanager | Tiếp nhận và định tuyến cảnh báo | Tùy chọn theo giai đoạn cảnh báo |
| cAdvisor | Thu thập metrics tài nguyên container | Chỉ bổ sung khi nhóm thống nhất |

Các phiên bản trên là phiên bản dự kiến/được sử dụng trong môi trường lab của nhóm. Nếu thay đổi phiên bản, cần cập nhật tài liệu và kiểm tra tính tương thích.

## 3. Kiến trúc hệ thống

### 3.1. Kiến trúc tổng quan

```text
             Linux Host / Lab Environment
                         |
                         v
                  Node Exporter
                         |
                         | System Metrics
                         v
                    Prometheus
                         |
                +--------+--------+
                |                 |
                v                 v
             Grafana          Alert Rules
                |                 |
                v                 v
        Monitoring Dashboard  Alertmanager
                                  |
                                  v
                            Notifications
```

Trong kiến trúc trên:

- Node Exporter cung cấp metrics tài nguyên hệ thống.
- Prometheus định kỳ thu thập metrics từ các target đã cấu hình.
- Prometheus lưu trữ dữ liệu và hỗ trợ truy vấn bằng PromQL.
- Grafana kết nối Prometheus để trực quan hóa dữ liệu.
- Alert Rules xác định điều kiện phát sinh cảnh báo.
- Alertmanager có thể được tích hợp để tiếp nhận và định tuyến cảnh báo.

Các dịch vụ được kết nối thông qua Docker Network do Docker Compose quản lý.

### 3.2. Luồng hoạt động

1. Môi trường máy chủ hoặc dịch vụ thử nghiệm phát sinh dữ liệu hoạt động.
2. Node Exporter thu thập các chỉ số tài nguyên hệ thống mà nó được cấu hình để quan sát.
3. Prometheus định kỳ truy vấn exporter theo chu kỳ scrape.
4. Prometheus lưu trữ metrics và cung cấp dữ liệu cho truy vấn PromQL.
5. Grafana truy vấn Prometheus và hiển thị dữ liệu trên dashboard.
6. Prometheus đánh giá các quy tắc cảnh báo khi được cấu hình.
7. Alertmanager tiếp nhận và định tuyến cảnh báo nếu được triển khai.
8. Người dùng theo dõi tình trạng hệ thống thông qua dashboard và kết quả cảnh báo.

### 3.3. Phạm vi giám sát

Các nhóm metrics dự kiến:

| Nhóm metrics | Nội dung theo dõi |
|---|---|
| CPU | Mức sử dụng CPU theo thời gian |
| RAM | Dung lượng RAM đã sử dụng và còn khả dụng |
| Disk | Dung lượng ổ đĩa đã sử dụng và còn trống |
| Network | Lưu lượng dữ liệu nhận vào và gửi đi |
| Uptime | Thời gian hoạt động của hệ thống |
| Target Status | Trạng thái thu thập dữ liệu của target |
| Endpoint Status | Trạng thái truy cập dịch vụ thử nghiệm nếu triển khai kiểm tra endpoint |

**Lưu ý về môi trường Windows:** Docker Desktop chạy các container Linux thông qua môi trường Linux của Docker Desktop. Node Exporter trong cấu hình container thông thường cung cấp metrics của môi trường Linux mà nó được cấu hình để quan sát, không mặc nhiên đại diện cho toàn bộ thông số Windows host. Nếu cần giám sát trực tiếp Windows host, nhóm cần thống nhất giải pháp exporter phù hợp.

## 4. Yêu cầu môi trường

Trước khi triển khai, cần chuẩn bị:

- Máy tính sử dụng Windows 10/11.
- Docker Desktop đã cài đặt và khởi động.
- Docker Compose V2.
- Visual Studio Code hoặc trình soạn thảo văn bản.
- PowerShell hoặc terminal tích hợp trong VS Code.
- Trình duyệt web hiện đại.
- Kết nối Internet để tải Docker Image.

### 4.1. Kiểm tra Docker

Mở PowerShell và thực hiện:

```powershell
docker --version
docker compose version
docker info
```

Đảm bảo Docker Desktop đã khởi động và Docker Engine đang hoạt động.

Nếu lệnh `docker info` không thực hiện được, cần kiểm tra trạng thái Docker Desktop trước khi triển khai.

## 5. Cấu trúc thư mục dự án

Cấu trúc thư mục GitHub dự kiến theo tài liệu dự án:

```text
N47-Monitoring/
│
├── docker-compose.yml
├── README.md
├── AI_WORKING_RULES.md
│
├── prometheus/
│   ├── prometheus.yml
│   └── rules/
│       └── alert_rules.yml
│
├── grafana/
│   ├── provisioning/
│   └── dashboards/
│
├── exporters/
│   └── blackbox/
│       └── blackbox.yml
│
├── scripts/
│   ├── cpu_test/
│   └── disk_test/
│
├── tests/
│   ├── test_plan.md
│   ├── test_cases.md
│   └── results/
│
├── docs/
│   ├── architecture/
│   ├── scope/
│   ├── runbook/
│   └── reports/
│
└── screenshots/
    ├── prometheus/
    ├── grafana/
    └── alerts/
```

### 5.1. Ý nghĩa các thư mục

| Thư mục/File | Chức năng |
|---|---|
| `docker-compose.yml` | Khai báo các dịch vụ, network, volume và cấu hình triển khai |
| `README.md` | Hướng dẫn cài đặt, triển khai và vận hành |
| `AI_WORKING_RULES.md` | Quy định làm việc và sử dụng công cụ AI của nhóm |
| `prometheus/prometheus.yml` | Cấu hình thu thập metrics |
| `prometheus/rules/` | Lưu các quy tắc cảnh báo |
| `grafana/provisioning/` | Cấu hình tự động nguồn dữ liệu và dashboard khi được triển khai |
| `grafana/dashboards/` | Lưu cấu hình dashboard Grafana |
| `exporters/blackbox/` | Lưu cấu hình Blackbox Exporter nếu sử dụng |
| `scripts/` | Chứa các script mô phỏng sự cố CPU và Disk |
| `tests/` | Chứa kế hoạch, test case và kết quả kiểm thử |
| `docs/` | Chứa tài liệu kiến trúc, phạm vi, runbook và báo cáo |
| `screenshots/` | Lưu ảnh minh chứng quá trình triển khai và kiểm thử |

Cấu trúc có thể được điều chỉnh khi triển khai thực tế, nhưng mọi thay đổi cần được thống nhất với nhóm để tránh xung đột giữa các thành viên.

## 6. Triển khai hệ thống

### Bước 1: Mở thư mục dự án

Mở PowerShell và di chuyển đến thư mục dự án:

```powershell
cd D:\N47-Monitoring
```

Kiểm tra các tệp:

```powershell
dir
```

Đảm bảo thư mục hiện tại có file:

```text
docker-compose.yml
```

### Bước 2: Kiểm tra cấu hình môi trường

Nếu dự án có file `.env.example`, có thể tạo file `.env`:

```powershell
Copy-Item .env.example .env
```

Mở file `.env` và kiểm tra các biến môi trường, ví dụ:

```env
GRAFANA_ADMIN_USER=admin
GRAFANA_ADMIN_PASSWORD=your_password
```

Giá trị thực tế phải thống nhất với các biến được khai báo trong `docker-compose.yml`.

Không đưa mật khẩu hoặc thông tin bí mật vào GitHub. File `.env` cần được đưa vào `.gitignore`.

Nếu dự án chưa sử dụng file `.env`, có thể cấu hình trực tiếp giá trị mặc định trong Docker Compose theo thống nhất của nhóm.

### Bước 3: Kiểm tra cấu hình Docker Compose

Chạy:

```powershell
docker compose config
```

Nếu cấu hình hợp lệ, Docker Compose sẽ hiển thị cấu hình sau khi phân tích các file và biến môi trường.

Nếu có lỗi, kiểm tra lại:

- Cú pháp YAML.
- Tên dịch vụ.
- Đường dẫn mount volume.
- Cấu hình port.
- Biến môi trường.
- Đường dẫn file cấu hình Prometheus và Grafana.

### Bước 4: Khởi chạy hệ thống

Chạy:

```powershell
docker compose up -d
```

Docker Compose sẽ tạo network, volume và khởi động các container được khai báo.

Lần triển khai đầu tiên có thể mất thời gian do Docker cần tải các image.

### Bước 5: Kiểm tra trạng thái container

Chạy:

```powershell
docker compose ps
```

Các dịch vụ chính cần kiểm tra:

| Dịch vụ | Cổng mặc định | Chức năng |
|---|---:|---|
| `prometheus` | 9090 | Thu thập và truy vấn metrics |
| `node-exporter` | 9100 | Cung cấp metrics hệ thống |
| `grafana` | 3000 | Dashboard giám sát |

Các dịch vụ mở rộng như Blackbox Exporter, Alertmanager hoặc container mô phỏng sẽ xuất hiện khi được khai báo trong cấu hình Compose tương ứng.

Cần kiểm tra trạng thái container, log và healthcheck nếu được cấu hình. Container ở trạng thái `Up` chưa đủ để kết luận toàn bộ hệ thống monitoring hoạt động chính xác.

### Bước 6: Kiểm tra log

Xem log của toàn bộ dịch vụ:

```powershell
docker compose logs --tail=100
```

Xem log riêng từng dịch vụ:

```powershell
docker compose logs prometheus
docker compose logs node-exporter
docker compose logs grafana
```

Theo dõi log liên tục:

```powershell
docker compose logs -f
```

Nhấn `Ctrl + C` để kết thúc theo dõi log. Thao tác này không dừng các container.

## 7. Truy cập hệ thống

Sau khi các container khởi động thành công, truy cập các địa chỉ:

| Dịch vụ | URL |
|---|---|
| Prometheus | http://localhost:9090 |
| Prometheus Targets | http://localhost:9090/targets |
| Prometheus Graph | http://localhost:9090/graph |
| Node Exporter | http://localhost:9100/metrics |
| Grafana | http://localhost:3000 |

### 7.1. Đăng nhập Grafana

Thông tin đăng nhập phụ thuộc vào cấu hình trong Docker Compose hoặc file `.env`.

Ví dụ môi trường lab:

- Username: `admin`
- Password: Giá trị được khai báo trong `GRAFANA_ADMIN_PASSWORD`.

Không sử dụng mật khẩu mặc định hoặc mật khẩu thử nghiệm trong môi trường production.

### 7.2. Kiểm tra Prometheus Targets

Truy cập:

```text
http://localhost:9090/targets
```

Kiểm tra các target đã cấu hình, tối thiểu gồm:

- `prometheus`
- `node-exporter`

Target có trạng thái `UP` nghĩa là Prometheus đang scrape thành công target đó.

Target có trạng thái `DOWN` cần được kiểm tra lại cấu hình địa chỉ, network, port và trạng thái exporter.

## 8. Cấu hình Prometheus trong Grafana

Grafana cần kết nối với Prometheus để truy vấn và hiển thị metrics.

### 8.1. Cấu hình Data Source thủ công

1. Đăng nhập Grafana.
2. Mở **Connections → Data sources**.
3. Chọn **Add data source**.
4. Chọn **Prometheus**.
5. Nhập URL:

```text
http://prometheus:9090
```

6. Chọn **Save & test**.

Sử dụng tên dịch vụ `prometheus` vì Grafana và Prometheus giao tiếp thông qua Docker Network nội bộ.

Không sử dụng `localhost:9090` trong cấu hình Data Source khi Grafana và Prometheus đang chạy ở hai container riêng biệt.

### 8.2. Cấu hình Provisioning

Theo cấu trúc dự án, nhóm có thể cấu hình tự động Data Source và Dashboard thông qua:

```text
grafana/
└── provisioning/
    ├── datasources/
    └── dashboards/
```

Cách này giúp cấu hình được nạp tự động khi triển khai lại hệ thống, hạn chế thao tác thủ công trên giao diện Grafana.

Việc triển khai Provisioning cần được phối hợp với thành viên phụ trách Grafana.

## 9. Kiểm tra metrics bằng PromQL

Truy cập:

```text
http://localhost:9090/graph
```

Thực hiện các truy vấn sau để kiểm tra dữ liệu.

### 9.1. Kiểm tra trạng thái thu thập dữ liệu

```promql
up
```

Ý nghĩa:

- `1`: Prometheus scrape target thành công.
- `0`: Prometheus không scrape được target.

### 9.2. Kiểm tra CPU

Xem metric CPU:

```promql
node_cpu_seconds_total
```

Tính phần trăm sử dụng CPU trung bình theo instance:

```promql
100 * (1 - avg by (instance) (
  rate(node_cpu_seconds_total{mode="idle"}[5m])
))
```

### 9.3. Kiểm tra RAM

Xem dung lượng RAM khả dụng:

```promql
node_memory_MemAvailable_bytes
```

Xem phần trăm RAM đang sử dụng:

```promql
100 * (
  1 -
  node_memory_MemAvailable_bytes
  /
  node_memory_MemTotal_bytes
)
```

### 9.4. Kiểm tra Disk

Tính phần trăm dung lượng filesystem đã sử dụng:

```promql
100 * (
  1 -
  (
    node_filesystem_avail_bytes{
      fstype!~"tmpfs|overlay|squashfs|tracefs|nsfs"
    }
    /
    node_filesystem_size_bytes{
      fstype!~"tmpfs|overlay|squashfs|tracefs|nsfs"
    }
  )
)
```

Cần kiểm tra kết quả và loại bỏ các filesystem không thuộc phạm vi cần giám sát nếu có.

### 9.5. Kiểm tra Network

Lưu lượng nhận vào:

```promql
rate(node_network_receive_bytes_total[5m])
```

Lưu lượng gửi đi:

```promql
rate(node_network_transmit_bytes_total[5m])
```

Các metric chỉ xuất hiện khi target hoạt động và exporter cung cấp metric tương ứng.

## 10. Docker Network và Volume

### 10.1. Docker Network

Docker Compose tự động tạo network cho các dịch vụ trong cùng project nếu không khai báo network riêng.

Các container có thể giao tiếp với nhau bằng tên service.

Ví dụ:

```text
Grafana
   |
   | http://prometheus:9090
   v
Prometheus
   |
   | http://node-exporter:9100/metrics
   v
Node Exporter
```

Không cần sử dụng địa chỉ IP container cố định vì Docker Compose hỗ trợ phân giải tên dịch vụ trong network.

### 10.2. Docker Volume

Các named volume được sử dụng để lưu trữ dữ liệu cần giữ lại sau khi container bị dừng hoặc tạo lại.

Các dữ liệu cần được bảo toàn gồm:

- Dữ liệu time-series của Prometheus.
- Cấu hình và dữ liệu quản lý của Grafana theo cách triển khai.

Tên volume và đường dẫn mount thực tế phải thống nhất với `docker-compose.yml`.

Không xóa volume nếu cần giữ lịch sử metrics hoặc dashboard.

## 11. Các lệnh vận hành thường dùng

### Khởi chạy dịch vụ

```powershell
docker compose up -d
```

### Kiểm tra trạng thái

```powershell
docker compose ps
```

### Xem log

```powershell
docker compose logs -f
```

### Xem log riêng một dịch vụ

```powershell
docker compose logs -f prometheus
docker compose logs -f grafana
docker compose logs -f node-exporter
```

### Khởi động lại toàn bộ dịch vụ

```powershell
docker compose restart
```

### Khởi động lại một dịch vụ

```powershell
docker compose restart prometheus
```

### Dừng hệ thống

```powershell
docker compose stop
```

### Dừng và xóa container, network do Compose tạo

```powershell
docker compose down
```

Lệnh trên giữ lại các named volume.

### Xóa cả dữ liệu volume

```powershell
docker compose down -v
```

**Cảnh báo:** Không chạy `docker compose down -v` nếu muốn giữ dữ liệu metrics và dữ liệu Grafana. Lệnh này xóa các named volume do Compose quản lý.

## 12. Xử lý sự cố

### 12.1. Docker không tìm thấy file Compose

Thông báo:

```text
no configuration file provided: not found
```

Cách xử lý:

```powershell
cd D:\N47-Monitoring
dir
```

Kiểm tra file có tên chính xác:

```text
docker-compose.yml
```

hoặc:

```text
compose.yaml
```

### 12.2. Docker Engine không hoạt động

Kiểm tra Docker Desktop đã khởi động hay chưa.

Chạy:

```powershell
docker info
```

Nếu không kết nối được Docker Engine, cần xử lý trạng thái Docker Desktop trước khi chạy Compose.

### 12.3. Lỗi tải Docker Image hoặc EOF

Ví dụ thông báo:

```text
failed to copy: httpReadSeeker: failed open
```

Cách xử lý:

1. Kiểm tra kết nối Internet.
2. Đảm bảo Docker Desktop đang hoạt động.
3. Thử tải lại image theo phiên bản dự án:

```powershell
docker pull prom/prometheus:v3.5.0
docker pull prom/node-exporter:v1.9.1
docker pull grafana/grafana:12.1.0
```

4. Nếu vẫn lỗi, kiểm tra VPN, proxy hoặc thử kết nối mạng khác.

### 12.4. Prometheus Target ở trạng thái DOWN

Kiểm tra file:

```text
prometheus/prometheus.yml
```

Cấu hình tham khảo:

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["prometheus:9090"]

  - job_name: "node-exporter"
    static_configs:
      - targets: ["node-exporter:9100"]
```

Sau khi chỉnh sửa cấu hình, khởi động lại Prometheus:

```powershell
docker compose restart prometheus
```

Sau đó truy cập lại:

```text
http://localhost:9090/targets
```

Lưu ý: Cấu hình trên là ví dụ cho hai target chính. Nếu nhóm bổ sung exporter hoặc dịch vụ mô phỏng, cần khai báo thêm scrape job tương ứng.

### 12.5. Grafana không kết nối được Prometheus

Kiểm tra Data Source URL:

```text
http://prometheus:9090
```

Không dùng:

```text
http://localhost:9090
```

trong cấu hình Data Source của Grafana khi hai dịch vụ chạy trong các container riêng biệt.

Đồng thời kiểm tra:

- Container Prometheus có đang chạy không.
- Grafana và Prometheus có cùng Docker Network không.
- Prometheus có lắng nghe cổng 9090 không.
- Log Grafana và Prometheus có lỗi kết nối không.

## 13. Kiểm thử và tiêu chí nghiệm thu phần triển khai

Phần triển khai Docker cần cung cấp bằng chứng để nhóm kiểm tra khả năng hoạt động của môi trường lab.

| Mã | Nội dung kiểm tra | Kết quả mong đợi | Bằng chứng |
|---|---|---|---|
| DEP-01 | Khởi chạy Docker Compose | Các container được tạo và khởi động | `docker compose ps` |
| DEP-02 | Kiểm tra Docker Network | Các dịch vụ liên lạc qua tên service | Cấu hình Compose và kiểm tra kết nối |
| DEP-03 | Kiểm tra Volume | Dữ liệu được lưu và giữ lại sau khi dừng container | Cấu hình volume và kiểm tra dữ liệu |
| DEP-04 | Kiểm tra Prometheus | Giao diện Prometheus truy cập được | Ảnh giao diện |
| DEP-05 | Kiểm tra Node Exporter | Endpoint `/metrics` trả về metrics | Nội dung `/metrics` |
| DEP-06 | Kiểm tra Prometheus Targets | Các target chính ở trạng thái UP | Ảnh trang Targets |
| DEP-07 | Kiểm tra Grafana | Giao diện Grafana truy cập được | Ảnh giao diện |
| DEP-08 | Kiểm tra kết nối Grafana | Grafana truy vấn được Prometheus | Kết quả Save & test |
| DEP-09 | Kiểm tra triển khai lại | Có thể dừng và khởi chạy lại hệ thống | Log và trạng thái container |

### 13.1. Phối hợp kiểm thử với các thành viên

- TV2: chuẩn bị Docker, Docker Compose, Network, Volume và môi trường container.
- TV3: kiểm tra thu thập metrics, cấu hình Prometheus và truy vấn PromQL.
- TV4: kiểm tra kết nối Grafana và dashboard.
- TV5: phối hợp triển khai cảnh báo và mô phỏng sự cố.
- TV6: thực hiện kiểm thử, ghi nhận kết quả và đánh giá KPI.
- TV1: kiểm soát tích hợp và xác nhận kết quả toàn hệ thống.

Việc phân công xác định người chịu trách nhiệm chính; các thành viên vẫn cần phối hợp kiểm thử chéo.

## 14. Sản phẩm bàn giao của TV2

Theo phân công dự án, TV2 phụ trách môi trường Docker, Docker Compose và triển khai các container.

Các sản phẩm cần bàn giao:

| STT | Sản phẩm | Mô tả |
|---|---|---|
| 1 | `docker-compose.yml` | Cấu hình các dịch vụ và cách triển khai container |
| 2 | Docker Network | Cấu hình mạng giao tiếp giữa các dịch vụ |
| 3 | Docker Volume | Cấu hình lưu trữ dữ liệu bền vững |
| 4 | Container deployment | Các dịch vụ được triển khai và chạy trong môi trường lab |
| 5 | README.md | Hướng dẫn cài đặt, triển khai, kiểm tra và vận hành |
| 6 | Ảnh minh chứng | Ảnh container status, Prometheus, Node Exporter và Grafana |
| 7 | FR-09 | Phối hợp dựng container dịch vụ mô phỏng theo yêu cầu dự án |

Các sản phẩm phải được đưa vào repository chung và có thể kiểm tra, triển khai lại.

## 15. Giới hạn triển khai

Hệ thống được xây dựng dưới dạng prototype/PoC trong môi trường thử nghiệm.

Các giới hạn cần lưu ý:

- Số lượng máy chủ và dịch vụ giám sát phụ thuộc vào tài nguyên máy tính của nhóm.
- Khả năng giám sát phụ thuộc vào exporter và dữ liệu mà từng thành phần cung cấp.
- Thời gian phát hiện cảnh báo phụ thuộc chu kỳ scrape, chu kỳ đánh giá và điều kiện cảnh báo.
- Không sử dụng cấu hình lab để triển khai trực tiếp lên máy chủ production khi chưa được đánh giá và phê duyệt.

Các nội dung ngoài phạm vi của dự án gồm:

- Thay thế hệ thống NOC hoặc DCIM chuyên nghiệp.
- Giám sát hạ tầng doanh nghiệp trong môi trường production.
- Quản lý nhiều trung tâm dữ liệu trên quy mô lớn.
- Triển khai Kubernetes hoặc kiến trúc đa Cloud phức tạp.
- Tự động khắc phục sự cố trên máy chủ thật.
- Cam kết SLA hoặc giám sát 24/7.
- Phân tích dự đoán sự cố bằng AI/ML.
- Tích hợp với hệ thống nội bộ doanh nghiệp khi chưa được cấp quyền.

---

**Kết luận**

Phần triển khai Docker là nền tảng hạ tầng cho hệ thống N4.7. Docker Compose chịu trách nhiệm khởi tạo và quản lý các container; Docker Network hỗ trợ giao tiếp nội bộ; Docker Volume đảm bảo dữ liệu cần thiết được lưu trữ bền vững.

Sau khi hoàn thành phần này, nhóm có thể tiếp tục tích hợp Prometheus, Node Exporter, Grafana và các thành phần mở rộng để hoàn thiện hệ thống giám sát, kiểm thử và đánh giá theo yêu cầu dự án.