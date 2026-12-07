# Bài nộp Day 21 · DMS · Nhóm g01

Phiên bản: CVAT 2.84.0, dms_lab 1.1.0, guideline dms-lab-v1.1. Python 3.11, macOS và Windows.

Báo cáo: [report.md](report.md). Quyết định QC: [qc/qc_summary.json](qc/qc_summary.json).

## Nội dung

| Thư mục / tệp | Nội dung |
|---|---|
| `manifest/` | `clips.csv`, `frame_map.csv` từ gói `day21-g01` |
| `exports/before/`, `exports/after/` | 6 ZIP annotations-only mỗi lượt (3 state, 3 landmark), đã xoá tên tài khoản và email trong `<owner>`/`<assignee>` |
| `exports/overlap/` | 2 ZIP `-r2` của c1 gán độc lập |
| `normalized/` | đầu ra `normalize` từ `exports/after/` |
| `qc/before/`, `qc/after/` | `issues.csv`, `summary.json`, `report.html` của từng lượt |
| `qc/review_log.csv` | quyết định review từng flag và lỗi reviewer tìm thêm, kèm bằng chứng |
| `qc/agreement.json` | `compare --intersect` c1 (sau sửa) với c1-r2 |
| `qc/qc_input_before.yaml`, `qc/qc_input_after.yaml`, `qc/qc_summary.json`, `qc/qc_form.csv` | số liệu theo tầng, quyết định trước/sau, phiếu QC |

Không có ảnh, video, gói đề hay thông tin đăng nhập trong thư mục này.

## Lệnh chạy lại

Từ gốc repo, sau khi giải nén gói nhóm (`python -m zipfile -e day21-g01-package.zip .`):

```bash
python -m dms_lab prepare --manifest data/manifests/clips.csv --out data/prepared --seed 21
python -m dms_lab preflight --config config/lab.yaml --cvat on

# mỗi thành viên, trên CVAT của mình
python -m dms_lab create-tasks --clips c1 --apply              # A (B: c2, C: c3)
python -m dms_lab create-tasks --clips c1 --replica 2 --apply  # C: bản độc lập c1-r2
python -m dms_lab export --out exports/before
python -m dms_lab export --replica 2 --out exports/overlap      # C

# gom và kiểm (data engineer)
python -m dms_lab normalize --input exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before
python -m dms_lab normalize --input exports/after --out work/after
python -m dms_lab check --input work/after --out reports/after
python -m dms_lab normalize --input exports/overlap --out work/overlap
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json

# quyết định QC
python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json
python -m dms_lab qc --form-template qc/qc_form.csv
```

Chạy lại từ các ZIP trong `submission/exports/` (không cần CVAT):

```bash
python -m dms_lab normalize --input submission/exports/after --out work/after
python -m dms_lab check --input work/after --out reports/after
```

## Đóng góp

| Thành viên | Vai | Đóng góp |
|---|---|---|
| A · Nam | Annotator c1, data engineer, reviewer, report | Gán c1 (video + 4 ảnh), gom và làm sạch ZIP, chạy normalize/check/compare/qc, review flag, phân xử bất đồng c1, viết báo cáo. |
| B | Annotator c2 | Gán c2 (video 480 frame + 4 ảnh, gồm LaPa c2r): hướng nhìn, quay đầu, nhìn điện thoại sát ngưỡng 29/30, mặt quay hẳn đi; export ZIP đã xoá thông tin tài khoản, chạy preflight, test, normalize/check trên Windows và đối chiếu lượt sửa. |
| C | Annotator c3, gán độc lập c1-r2 | Gán c3 (video 480 frame + 4 ảnh, gồm LaPa c3r) và gán độc lập c1-r2 (video + 3 ảnh) để đo đồng thuận; xử lý ca che khuất (khẩu trang, tay, kính râm), ảnh mờ và ca sát ngưỡng event; viết mục ca khó c3 trong report. |
