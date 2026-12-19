
# TMS - Hệ thống Quản lý Đào tạo (ICTU)

## Thông tin dự án

- **Môn học:** Phân tích và Quản lý Yêu cầu (AMS331)
- **Thời gian:** 12 tháng
- **Team:** 12 người (3 BA, 5 Dev, 2 QA, 1 PO, 1 RE Lead)
- **Mô hình:** Hybrid (upfront planning + Agile/Scrum)

## Cấu trúc quản lý yêu cầu

### Phân cấp yêu cầu

- **NEED** → Epic issue + Label NEED tương ứng
- **FEAT** → Label `feature` + Epic issue
- **UC** → Issue với label `use-case`
- **SUPL** → Issue với label `non-functional`

### Trạng thái yêu cầu

| Cột Projects | Ý nghĩa |
|---|---|
| Backlog | Chưa được ưu tiên cho Sprint hiện tại |
| In Analysis | BA đang phân tích |
| Specified | Đã có Acceptance Criteria |
| In Development | Developer đang lập trình |
| In Review | QA đang kiểm thử |
| Done | Đã hoàn thành, đã merge |

### Milestones

- **Phase 1 — MVP:** Tháng 1–4
- **Phase 2 — Enhanced:** Tháng 5–8
- **Phase 3 — Advanced:** Tháng 9–12

### Traceability

- Mỗi NEED được liên kết với các FEAT tương ứng.
- Mỗi FEAT chứa task list liên kết đến các UC và SUPL.
- Mỗi UC issue tham chiếu đến FEAT và NEED tương ứng.
- Mỗi PR (Pull Request) phải mention ít nhất 1 issue.

### Liên kết nhanh

- [Kanban Board](https://github.com/dtc245200068-arch?tab=projects)
- [Issue Templates](https://github.com/dtc245200068-arch/tms-requirements/issues/new/choose)
- [Traceability Matrix](https://github.com/dtc245200068-arch/tms-requirements/wiki/Traceability)
