# 🤖 Multi-Agent System for Software Development

## Tổng quan

Hệ thống Multi-Agent được thiết kế để hỗ trợ **toàn bộ vòng đời phát triển phần mềm** (SDLC).
Mỗi agent đảm nhận một vai trò chuyên biệt, phối hợp với nhau thông qua một Orchestrator trung tâm.

## 🏗️ Kiến trúc hệ thống

```
                    ┌─────────────────────┐
                    │   🎯 ORCHESTRATOR   │
                    │   (Điều phối viên)   │
                    └──────────┬──────────┘
                               │
        ┌──────────────────────┼──────────────────────┐
        │                      │                       │
   ┌────▼────┐          ┌─────▼─────┐          ┌─────▼─────┐
   │ Phase 1 │          │  Phase 2  │          │  Phase 3  │
   │ PLAN    │          │  BUILD    │          │  DELIVER  │
   └────┬────┘          └─────┬─────┘          └─────┬─────┘
        │                     │                      │
   ┌────▼────────┐     ┌─────▼──────────┐    ┌─────▼──────────┐
   │ PM Agent    │     │ Architect Agent│    │ QA Agent       │
   │ BA Agent    │     │ Backend Agent  │    │ Security Agent │
   │ UX Agent    │     │ Frontend Agent │    │ DevOps Agent   │
   └─────────────┘     │ DB Agent      │    │ Doc Agent      │
                        └───────────────┘    └────────────────┘
```

## 📋 Danh sách Agents

| # | Agent | Vai trò | Phase |
|---|-------|---------|-------|
| 1 | **Orchestrator** | Điều phối tất cả agents | Core |
| 2 | **PM Agent** | Quản lý dự án, phân rã task | Plan |
| 3 | **BA Agent** | Phân tích nghiệp vụ, viết requirement | Plan |
| 4 | **UX Agent** | Thiết kế UI/UX, wireframe | Plan |
| 5 | **Architect Agent** | Thiết kế kiến trúc hệ thống | Build |
| 6 | **Backend Agent** | Phát triển backend/API | Build |
| 7 | **Frontend Agent** | Phát triển frontend/UI | Build |
| 8 | **Mobile Agent** | Phát triển mobile app (React Native/Flutter) | Build |
| 9 | **Database Agent** | Thiết kế & quản lý database | Build |
| 10 | **QA Agent** | Testing & đảm bảo chất lượng | Deliver |
| 11 | **Performance Agent** | Kiểm thử & tối ưu hiệu năng | Deliver |
| 12 | **Security Agent** | Kiểm tra bảo mật | Deliver |
| 13 | **DevOps Agent** | CI/CD, deployment, infra | Deliver |
| 14 | **Documentation Agent** | Viết tài liệu kỹ thuật | Deliver |

## 🔄 Workflow

```
User Request
    │
    ▼
Orchestrator phân tích yêu cầu
    │
    ▼
PM Agent tạo project plan & task breakdown
    │
    ▼
BA Agent viết user stories & requirements
    │
    ▼
UX Agent thiết kế wireframe/mockup
    │
    ▼
Architect Agent thiết kế system architecture
    │
    ├──► Backend Agent phát triển API
    ├──► Frontend Agent phát triển UI
    ├──► Mobile Agent phát triển mobile app
    └──► Database Agent thiết kế schema
         │
         ▼
    ┌── QA Agent testing
    ├── Performance Agent load test & optimization
    └── Security Agent review bảo mật
         │
         ▼
    DevOps Agent deploy
         │
         ▼
    Documentation Agent viết docs
         │
         ▼
    Orchestrator tổng hợp & báo cáo
```

## 📁 Cấu trúc thư mục

```
multi-agent-system/
├── README.md
├── QUICKSTART.md
├── .github/
│   └── agents/
│       ├── orchestrator.agent.md    # Agent điều phối
│       ├── pm.agent.md              # Project Manager
│       ├── ba.agent.md              # Business Analyst
│       ├── ux.agent.md              # UX Designer
│       ├── architect.agent.md       # System Architect
│       ├── backend.agent.md         # Backend Developer
│       ├── frontend.agent.md        # Frontend Developer
│       ├── mobile.agent.md          # Mobile Developer
│       ├── database.agent.md        # Database Engineer
│       ├── qa.agent.md              # QA Engineer
│       ├── performance.agent.md     # Performance Engineer
│       ├── security.agent.md        # Security Engineer
│       ├── devops.agent.md          # DevOps Engineer
│       └── documentation.agent.md   # Technical Writer
├── protocols/
│   ├── communication.md         # Giao thức giao tiếp giữa agents
│   ├── handoff.md               # Quy trình bàn giao công việc
│   ├── escalation.md            # Quy trình xử lý vấn đề
│   ├── feedback-loop.md         # Quy trình phản hồi ngược 🆕
│   └── tools-and-modules.md     # Registry: Tools & AI Modules
├── templates/
│   ├── project-brief.md         # Template khởi tạo dự án
│   ├── task-ticket.md           # Template task
│   └── review-checklist.md      # Checklist review
└── examples/
    └── example-project.md       # Ví dụ sử dụng
```
├── protocols/
│   ├── communication.md         # Giao thức giao tiếp giữa agents
│   ├── handoff.md               # Quy trình bàn giao công việc
│   ├── escalation.md            # Quy trình xử lý vấn đề
│   ├── feedback-loop.md         # Quy trình phản hồi ngược 🆕
│   └── tools-and-modules.md     # Registry: Tools & AI Modules
├── templates/
│   ├── project-brief.md         # Template khởi tạo dự án
│   ├── task-ticket.md           # Template task
│   └── review-checklist.md      # Checklist review
└── examples/
    └── example-project.md       # Ví dụ sử dụng
```

## 🚀 Cách sử dụng

1. Copy toàn bộ thư mục `.github/agents/` vào system prompt hoặc context của AI
2. Bắt đầu bằng cách gọi **Orchestrator** với yêu cầu dự án
3. Orchestrator sẽ tự động phân công và điều phối các agent khác
4. Mỗi agent sẽ tạo output theo format chuẩn và bàn giao cho agent tiếp theo

## 📝 Nguyên tắc thiết kế

- **Single Responsibility**: Mỗi agent chỉ làm một việc, làm tốt nhất
- **Clear Interface**: Input/Output rõ ràng giữa các agent
- **Reusable**: Có thể dùng cho bất kỳ dự án phần mềm nào
- **Scalable**: Dễ dàng thêm/bớt agent theo nhu cầu
- **Language Agnostic**: Không phụ thuộc vào ngôn ngữ/framework cụ thể
- **Least Privilege Tools**: Mỗi agent chỉ được cấp tools TỐI THIỂU cần thiết
- **Specialized AI Modules**: 126 AI modules chuyên biệt, phân bổ phù hợp từng vai trò
- **Scope Isolation**: Agents chỉ write trong scope của mình (BE không sửa FE và ngược lại)
- **Feedback Loop**: Hệ thống tự điều chỉnh khi phát hiện vấn đề ở phase sau
- **Early Parallelization**: Agents có thể bắt đầu sớm với draft handoff
- **Learning & Improvement**: Orchestrator học từ mỗi dự án để cải thiện ước lượng và pipeline

## 🎨 Figma MCP Configuration

Hệ thống hỗ trợ thiết kế và đọc Figma thông qua MCP (UX tạo Figma, Frontend lấy thiết kế).

### 1) Kích hoạt quyền Figma cho agents
- UX Agent: [(.github/agents/ux.agent.md)](.github/agents/ux.agent.md)
- Frontend Agent: [(.github/agents/frontend.agent.md)](.github/agents/frontend.agent.md)

### 2) Chuẩn bị Figma API Token
- Tạo token tại Figma: Settings → Personal access tokens
- Lưu token dưới dạng biến môi trường: `FIGMA_ACCESS_TOKEN`

### 3) Thiết lập MCP server (tùy môi trường)
- Nếu bạn dùng cấu hình MCP tập trung, đảm bảo có provider Figma và map `figma/*` tools
- Khi chạy agent, dùng URL Figma để đọc hoặc thiết kế (fileKey, nodeId)

### 4) Luồng làm việc
- UX Agent tạo Figma frames/components/design system
- Frontend Agent lấy design context/tokens từ Figma để implement UI
