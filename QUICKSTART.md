# 🚀 Quick Start Guide - Hướng dẫn sử dụng nhanh

## Cách sử dụng hệ thống Multi-Agent

### Phương pháp 1: Dùng với AI Chat (ChatGPT, Claude, etc.)

#### Bước 1: Load Agent vào context
Copy nội dung file agent cần dùng vào system prompt hoặc đầu conversation.

**Cách đơn giản nhất**: Copy file `.github/agents/orchestrator.agent.md` và mô tả dự án:

```
[Paste nội dung .github/agents/orchestrator.agent.md]

---

Tôi cần bạn đóng vai Orchestrator. Đây là dự án của tôi:
[Mô tả dự án]
```

#### Bước 2: Orchestrator phân tích và bắt đầu pipeline
Orchestrator sẽ tự phân tích và gọi từng agent theo thứ tự.

#### Bước 3: Khi cần agent cụ thể
```
Bây giờ hãy đóng vai [Agent Name]. Đây là context:
[Paste nội dung .github/agents/<agent>.agent.md]
[Paste output từ agent trước]
```

### Phương pháp 2: Dùng với Cursor/Copilot/Codebase

#### Bước 1: Thêm vào project rules
Copy các file agent trong `.github/agents/` vào thư mục rules phù hợp.

#### Bước 2: Reference khi cần
```
@orchestrator Phân tích yêu cầu này: [yêu cầu]
@backend Implement API endpoint cho user login
@qa Review code này và viết test cases
```

### Phương pháp 3: Tổ hợp linh hoạt

Không nhất thiết phải chạy full pipeline. Tùy nhu cầu:

| Tôi cần... | Agents cần dùng |
|-------------|-----------------|
| Lên ý tưởng + plan | Orchestrator → PM |
| Viết requirements | PM → BA |
| Thiết kế UI | BA → UX |
| Thiết kế architecture | BA → Architect |
| Code backend | Architect → Backend + DB |
| Code frontend | UX → Architect → Frontend |
| Code mobile app | UX → Architect → Mobile |
| Code fullstack (web + mobile) | Architect → Backend + Frontend + Mobile + DB |
| Review code | QA + Security |
| Performance testing | Performance |
| Deploy | DevOps |
| Viết docs | Documentation |
| Full project từ A-Z | All 14 agents |

---

## Tips sử dụng hiệu quả

1. **Bắt đầu từ Orchestrator**: Luôn bắt đầu bằng Orchestrator để có plan rõ ràng
2. **Cung cấp context đầy đủ**: Càng nhiều thông tin → output càng chất lượng
3. **Chạy tuần tự**: Đảm bảo output agent trước là input cho agent sau
4. **Review mỗi bước**: Kiểm tra output trước khi chuyển sang agent tiếp
5. **Tùy chỉnh**: Sửa các file agent cho phù hợp với tech stack/convention của bạn
6. **Iterative**: Có thể quay lại agent trước nếu phát hiện vấn đề

---

## 🎨 Figma MCP Setup (UX → Frontend)

1. Tạo Figma API token: Settings → Personal access tokens
2. Đặt biến môi trường: `FIGMA_ACCESS_TOKEN`
3. Đảm bảo MCP server có provider Figma và mapping `figma/*`
4. UX Agent dùng Figma để thiết kế, Frontend Agent lấy design context/tokens để implement

## Tùy chỉnh cho dự án cụ thể

Bạn có thể customize:
- **Tech stack**: Thay React bằng Vue, Node.js bằng Python, etc.
- **Templates**: Thêm fields vào task ticket, review checklist
- **Agents**: Thêm agent mới (AI/ML Agent, Mobile Agent, etc.) — Đã bao gồm Mobile + Performance Agent
- **Protocols**: Điều chỉnh quy trình handoff, feedback loop cho team bạn
- **Standards**: Thêm coding standards riêng của team
