# Tích hợp Gemini qua LangChain

Created by Haihs on 29/11/2026
Trạng thái: Accepted (user yêu cầu trực tiếp)

## Hành vi
- Thêm model Gemini vào `ai_models.yaml` với `provider: langchain` (contract API/SSE không đổi).
- `LangchainProvider` chọn `ChatGoogleGenerativeAI` (`@langchain/google-genai`) khi `modelName` bắt đầu bằng `gemini`, ngược lại giữ `ChatGroq`.
- Biến môi trường mới: `GOOGLE_API_KEY`.
- Phần format message, ảnh base64, stream SSE, usage dùng lại nguyên.

## Ngoài phạm vi
Không thêm trường `vendor` trong YAML (shortcut: nhận diện theo prefix tên model; nâng cấp khi có thêm vendor thứ 3).
