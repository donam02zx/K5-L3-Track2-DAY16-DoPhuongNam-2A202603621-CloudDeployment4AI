# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Cloud và cách triển khai | AWS · Terraform (`./aws/lab.sh deploy-tf v1`) |
| Tên lab và Region | `day16-2a202603621-tf` · `ap-southeast-2` (Sydney) |
| Release, provider và model | `v1` · `gemini` · `gemini-3.5-flash-lite` |
| Image digest | `sha256:5021111821dca49f12b9a34d6cd8f98f27ad791f336c3e9efa312c0f046f3b6b` |

Ghi chú Region: tài khoản AWS nằm trong một AWS Organization có SCP chặn mọi Region ngoài `ap-southeast-2` (`us-east-1` trả `UnauthorizedOperation ... explicit deny in a service control policy`), nên lab chạy ở Sydney.

## Deploy và kiểm chứng API

Dòng xác nhận deploy:

```text
Apply complete! Resources: 3 added, 0 changed, 0 destroyed.
task_definition = "arn:aws:ecs:ap-southeast-2:<account>:task-definition/day16-2a202603621-tf:1"
Deployed v1 (sha256:5021111821dca49f12b9a34d6cd8f98f27ad791f336c3e9efa312c0f046f3b6b). Run aws/lab.sh endpoint to get the task URL.
```

Image trong task definition: `<account>.dkr.ecr.ap-southeast-2.amazonaws.com/day16-2a202603621-tf@sha256:5021111821dca49f12b9a34d6cd8f98f27ad791f336c3e9efa312c0f046f3b6b`. ECS service `chatbot` chạy trên Fargate, cluster `day16-2a202603621-tf`.

Kết quả `./aws/lab.sh verify` (gọi `/healthz`, `/version`, `/chat`):

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gemini-3.5-flash-lite", "provider": "gemini", "request_id": "224c03eca3864b8f95ef304666057bed", "reply": "Theo ghi chú Day 16, việc triển khai chatbot trên cloud bao gồm các bước chính sau:\n\n1. **Đẩy Docker Image lên Registry:** Lưu trữ container image của chatbot (ví dụ: dùng Amazon ECR trên AWS hoặc Artifact Registry trên GCP).\n2. **Cấu hình và Bảo mật Secret:** Cung cấp các thông tin xác thực (credentials/API keys) khi container khởi động, đảm bảo không để lộ giá trị trong image hoặc application logs.\n3. **Triển khai và Vận hành Dịch vụ:** \n   * Trên **AWS**: Dùng ECS với Fargate để cấp phát tài nguyên tính toán và chạy dịch vụ.\n   * Trên **GCP**: Dùng Cloud Run để phục vụ container.\n4. **Giám sát:** Đẩy log hệ thống về CloudWatch (AWS) hoặc Cloud Logging (GCP) để theo dõi hoạt động."}
```

- Health: `status = ok`
- Release / provider / model: `v1` / `gemini` / `gemini-3.5-flash-lite`
- `request_id` trong response: `224c03eca3864b8f95ef304666057bed`

## Đối chiếu log

Kết quả `./aws/lab.sh logs` (CloudWatch Logs, log group `/ecs/day16-2a202603621-tf`):

```text
2026-11-30T10:30:43.531000+00:00 ecs/chatbot/1253f6c9bf0c4d7ebd138ea51539cb97 INFO:     chat_ok request_id=224c03eca3864b8f95ef304666057bed version=v1 latency_ms=3480 tool_calls=3
```

- `request_id` khớp với response: `224c03eca3864b8f95ef304666057bed`
- Release theo log: `v1`
- `tool_calls`: `3` · `latency_ms`: `3480`

## Danh tính, đường request và secret

- **Danh tính deploy:** IAM user `day16-cli` (`arn:aws:iam::<account>:user/day16-cli`), dùng qua AWS CLI profile `day16-sandbox`. Danh tính này chạy Terraform để tạo VPC, ECR, IAM role, ECS, CloudWatch log group; đẩy image lên ECR và ghi API key vào SSM Parameter Store.
- **Danh tính runtime:** IAM role `day16-2a202603621-tf-execution` (task execution role, trust `ecs-tasks.amazonaws.com`, giới hạn `aws:SourceAccount`). ECS dùng role này để kéo image từ ECR, ghi log vào CloudWatch và đọc đúng một SSM parameter (`ssm:GetParameters` trên ARN của key, kèm `kms:Decrypt`). Task không có task role, nên code trong container không có quyền AWS nào.
- **Đường request:** máy gọi → Internet → Internet Gateway của VPC `10.16.0.0/16` → public subnet → ENI có public IPv4 của Fargate task → security group chỉ mở TCP `8080` cho IPv4 của máy học viên (`/32`) → container `chatbot` (FastAPI, cổng 8080). Không có load balancer; `endpoint` lấy public IP từ ENI của task healthy. Egress chỉ mở `443` để container gọi Gemini API.
- **Secret:** API key nằm ở SSM Parameter Store dạng `SecureString`, tên `/day16/terraform/day16-2a202603621-tf/<lineage>/llm-api-key/gemini`. Task definition khai báo `secrets: [{name: LLM_API_KEY, valueFrom: <ARN parameter>}]`; khi khởi động task, ECS agent dùng execution role đọc parameter và inject thành biến môi trường `LLM_API_KEY`. Key không nằm trong image, task definition hay log.

## Dọn tài nguyên

Lệnh: `./aws/lab.sh destroy-tf` với `LAB_NAME=day16-2a202603621-tf`, `AWS_REGION=ap-southeast-2`, cùng checkout và state của lượt deploy.

```text
Destroy complete! Resources: 18 destroyed.
cleanup_ok lab=day16-2a202603621-tf
```

Kiểm tra lại sau khi dọn (Region `ap-southeast-2`): không còn ECS cluster, ECR repository, SSM parameter, log group `/ecs/day16*`, VPC gắn tag `course=day16`; IAM role `day16-2a202603621-tf-execution` trả `NoSuchEntity`.

## Phần tự chọn hoặc lỗi còn gặp

Lỗi đã gặp và cách xử lý khi chạy trên Windows (Git Bash):

1. `us-east-1` bị SCP của Organization chặn → chuyển sang `ap-southeast-2`.
2. `Unable to load paramfile file:///tmp/tmp...`: `aws.exe` không đọc được đường dẫn Git Bash → thêm hàm `native_path` (dùng `cygpath -m`) trong `aws/lab.sh`.
3. `Parameter name must be a fully qualified name`: Git Bash đổi `/day16/...` thành `C:/Program Files/Git/day16/...` → đặt `MSYS2_ARG_CONV_EXCL="/day16/;/ecs/;Key=Name"` trong `aws/lab.sh`.
4. `verify` báo `URLError`: mạng có hai IPv4 public; script lấy IP qua `checkip.amazonaws.com` (`203.205.17.217`) nhưng kết nối tới task đi ra bằng IP khác → deploy lại với `STUDENT_CIDR=14.238.145.227/32`.
5. `UnicodeEncodeError` khi in câu trả lời tiếng Việt trên console Windows → chạy với `PYTHONIOENCODING=utf-8`.
