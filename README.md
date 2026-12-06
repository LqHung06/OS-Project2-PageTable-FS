# Project 2: Page Table and File System (xv6-riscv)

Đồ án môn học **Hệ Điều Hành (Operating System)**  
Môi trường phát triển: **xv6 trên kiến trúc RISC-V** (Linux / WSL2 / QEMU)  
Kho mã nguồn: [OS-Project2-PageTable-FS](https://github.com/LqHung06/OS-Project2-PageTable-FS)

> **Lưu ý quan trọng về cấu trúc nhánh:**  
> Nhánh `main` chỉ chứa tài liệu tổng quan và phân công nhiệm vụ. Vì 2 phần của Project 2 dùng hai nhánh MIT xv6 độc lập với cấu hình hệ thống khác nhau (`LAB=pgtbl` vs `LAB=fs`), **toàn bộ mã nguồn bài làm nằm riêng trên 2 nhánh chính: `pgtbl` và `fs`**.

---

## 👥 Danh sách Thành viên & Phân công

| STT | Họ và Tên | MSSV | GitHub | Nhánh gốc | Nhiệm vụ chính | Điểm phần |
| :---: | :--- | :---: | :--- | :---: | :--- | :---: |
| 1 | **Lê Quốc Hưng** *(Trưởng nhóm)* | `24120184` | `@LqHung06` | `fs` | **4.2 Large file** — `itrunc()`, Kiểm thử toàn diện & Đóng gói | 4 *(chung)* |
| 2 | **Lê Công Minh Nhựt** | `24120211` | `@lecongminhnhut` | `fs` | **4.2 Large file** — Cấu trúc Inode & `bmap()` (doubly-indirect) | 4 *(chung)* |
| 3 | **Nguyễn Lê Anh Kiên** | `24120196` | `@NLAKien` | `pgtbl` | **4.1.1 Speed up system calls** (`ugetpid` / `USYSCALL`) & Đóng gói `page_table/` | 2 |
| 4 | **Võ Minh Khoa** | `24120194` | `@MartialKingHcmus` | `pgtbl` | **4.1.2 Print a page table** (`vmprint`) & Tổng hợp Report `page_table/` | 4 |

Xem chi tiết phạm vi code, câu hỏi lý thuyết và quy trình phối hợp tại [TASK_DIVISION.md](./TASK_DIVISION.md).

---

## 🌿 Cấu trúc nhánh Git & Quy trình PR

- **`main`** *(default)*: Tài liệu dự án (`README.md`, `TASK_DIVISION.md`).
- **`pgtbl`** *(protected — yêu cầu ≥ 1 approval)*: Phần 4.1 Page Table. Tag gốc: `pgtbl-base`.
- **`fs`** *(protected — yêu cầu ≥ 1 approval)*: Phần 4.2 File System. Tag gốc: `fs-base`.

### Quy tắc làm việc
1. **Không push trực tiếp** vào `pgtbl` hoặc `fs`.
2. Tách nhánh làm việc `feat/...` từ đúng nhánh gốc của phần mình phụ trách:
   ```bash
   git fetch origin
   git checkout -b feat/<ten-nhanh> origin/pgtbl   # hoặc origin/fs
   ```
3. Khi mở Pull Request trên GitHub, **nhớ đổi `base` từ `main` sang `pgtbl` hoặc `fs`** tương ứng, và tag bạn cùng cặp review/approve.

---

## 🚀 Hướng dẫn Build & Kiểm thử

```bash
make clean
make qemu
```
- **Thoát QEMU:** nhấn `Ctrl + a`, thả tay ra rồi nhấn `x`.

### Tiêu chí nghiệm thu (theo `Project 2.pdf`)
- **Nhánh `pgtbl`:** chạy `pgtbltest` pass `ugetpid_test: OK`, `vmprint()` in đúng page table tiến trình `init` (theo format thống nhất với Giảng viên/TA), và `usertests -q` đạt `ALL TESTS PASSED`. *(Bỏ qua `superpg`, `answers-pgtbl.txt`.)*
- **Nhánh `fs`:** chạy `bigfile` đạt `wrote 65803 blocks` và `bigfile done; ok`, xóa `big.file` thu hồi đủ block (chạy lại `bigfile` không lỗi), và `usertests -q` đạt `ALL TESTS PASSED`. *(Bỏ qua `symlinktest`.)*

---

## 📦 Cấu trúc gói nộp Moodle

```text
24120184_24120194_24120196_24120211.zip
├── page_table/
│   ├── 24120184_24120194_24120196_24120211_Report.pdf
│   ├── 24120184_24120194_24120196_24120211.patch       # git diff pgtbl-base
│   └── xv6_page_table.zip                              # đã make clean
└── file_system/
    ├── 24120184_24120194_24120196_24120211_Report.pdf
    ├── 24120184_24120194_24120196_24120211.patch       # git diff fs-base
    └── xv6_file_system.zip                             # đã make clean
```
