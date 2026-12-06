# Phân công nhiệm vụ — Operating System Project 2 (Nhóm 4 thành viên)

> **Tài liệu gốc:** `Project 2.pdf` (Page Table & File System — xv6-riscv)  
> **Repository:** `https://github.com/LqHung06/OS-Project2-PageTable-FS`  
> **Quy tắc Git:** 2 branch chính là `pgtbl` và `fs` (đã bật ruleset yêu cầu ít nhất **1 approval** trước khi merge). Mọi thành viên tạo nhánh `feat/...` từ nhánh gốc tương ứng, mở Pull Request và nhờ bạn cùng cặp review/approve.

---

## 1. Danh sách thành viên & Tổng quan công việc

| STT | Họ và tên | MSSV | Vai trò | Branch gốc | Nhiệm vụ chính | Điểm phần |
| :---: | :--- | :---: | :--- | :--- | :--- | :---: |
| 1 | **Nguyễn Lê Anh Kiên** | `24120196` | Thành viên | `pgtbl` | 4.1.1 Speed up system calls (`ugetpid` / `USYSCALL`) | 2 |
| 2 | **Võ Minh Khoa** | `24120194` | Thành viên | `pgtbl` | 4.1.2 Print a page table (`vmprint`) | 4 |
| 3 | **Lê Công Minh Nhựt** | `24120211` | Thành viên | `fs` | 4.2 Large file — Cấu trúc Inode & `bmap()` (doubly-indirect) | 4 *(chung)* |
| 4 | **Lê Quốc Hưng** | `24120184` | **Trưởng nhóm** | `fs` | 4.2 Large file — `itrunc()`, Kiểm thử toàn diện & Đóng gói nộp bài | 4 *(chung)* |

---

## 2. Lưu ý quan trọng trước khi code (Đối chiếu đề bài vs Repo MIT 2024)

1. **Xung đột format `vmprint()` cần xác nhận với Giảng viên/TA:**
   - Trong `Project 2.pdf` (trang 3–4), mẫu in dùng format **MIT 2022/2023 (in chỉ số PTE)**: `..0: pte 0x... pa 0x...` và chèn `if(p->pid==1) vmprint(p->pagetable);` vào `kernel/exec.c`.
   - Trong repo `pgtbl` hiện tại (MIT 2024), `grade-lab-pgtbl` kiểm tra test `pgtbltest: print_kpgtbl` với format **in địa chỉ ảo**: ` ..0x0000000000000000: pte ... pa ...` (có 1 dấu cách đầu dòng).
   - **Hành động:** Nhóm cần hỏi xác nhận Giảng viên/TA xem chấm theo mẫu PDF (`..0:`) hay theo `grade-lab-pgtbl` (` ..0x...`) trước khi chốt code của bài 4.1.2.
2. **Các test ngoài phạm vi đề bài trong `make grade`:**
   - Nhánh `pgtbl`: `grade-lab-pgtbl` có thêm `superpg`, `answers-pgtbl.txt`, `time` → **không thuộc yêu cầu `Project 2.pdf`**, không cần làm. Chỉ cần pass `pgtbltest: ugetpid`, `vmprint` (`print_kpgtbl` hoặc output lúc boot theo PDF), và `usertests: all tests`.
   - Nhánh `fs`: `grade-lab-fs` có thêm `symlinktest` (`symlinks`, `concurrent symlinks`) và `time` → **không thuộc yêu cầu `Project 2.pdf`**, không cần làm. Chỉ cần pass `running bigfile` và `usertests`.

---

## 3. Phân công chi tiết từng thành viên

### 1. Nguyễn Lê Anh Kiên (`24120196`) — Page Table: Speed up system calls (`ugetpid`) + Đóng gói `page_table/`
- **Nhánh làm việc:** `feat/usyscall` (tạo từ `pgtbl`)
- **Phạm vi code:**
  - `kernel/proc.h`: thêm trường lưu con trỏ `struct usyscall *usyscall;` vào `struct proc` (lưu ý `USYSCALL` và `struct usyscall` trong `kernel/memlayout.h` nằm trong `#ifdef LAB_PGTBL`).
  - `kernel/proc.c`:
    - `allocproc()`: cấp phát 1 page vật lý bằng `kalloc()`, **xóa sạch trang bằng `memset(p->usyscall, 0, PGSIZE);`** để tránh lộ dữ liệu rác sang userspace, rồi gán `p->usyscall->pid = p->pid;` (xử lý lỗi gọi `freeproc(p)` khi `kalloc()` thất bại).
    - `freeproc()`: giải phóng `p->usyscall` bằng `kfree()` và gán về `0`.
    - `proc_pagetable()`: map trang `p->usyscall` vào địa chỉ ảo `USYSCALL` với quyền **chỉ đọc cho userspace** (`PTE_R | PTE_U`, không có `PTE_W`, `PTE_X`). Nếu `mappages` lỗi thì phải `uvmunmap` cả `TRAMPOLINE` và `TRAPFRAME` rồi `uvmfree` trước khi trả về `0`.
    - `proc_freepagetable()`: gọi `uvmunmap(pagetable, USYSCALL, 1, 0);` trước khi giải phóng page table.
- **Kiểm thử:**
  - Chạy `pgtbltest` trong xv6, đảm bảo `ugetpid_test: OK`.
  - Chạy `usertests -q` trên nhánh `pgtbl` đạt `ALL TESTS PASSED` (đảm bảo không rò rỉ bộ nhớ `kalloc`/`kfree`).
- **Báo cáo & Vấn đáp:**
  - Viết mục **4.1.1** trong `page_table/24120184_24120194_24120196_24120211_Report.pdf`.
  - Trả lời câu hỏi đề bài: *"Which other xv6 system call(s) could be made faster using this shared page? Explain how."*
- **Phối hợp & Đóng gói:**
  - Review & approve PR `feat/vmprint` của **Võ Minh Khoa (`24120194`)**.
  - Sau khi cả 2 PR đã merge vào `pgtbl`, chạy kiểm tra các test mục tiêu trong `make grade` (`pgtbltest: ugetpid`, `print_kpgtbl`/boot output, `usertests`), xuất file `.patch` (`git diff pgtbl-base > 24120184_24120194_24120196_24120211.patch`) và nén `xv6_page_table.zip` (sau khi `make clean`).

---

### 2. Võ Minh Khoa (`24120194`) — Page Table: Print a page table (`vmprint`)
- **Nhánh làm việc:** `feat/vmprint` (tạo từ `pgtbl`)
- **Phạm vi code:**
  - `kernel/vm.c`: hoàn thiện hàm `vmprint(pagetable_t pagetable)` *(stub đã có sẵn ở cuối file trong `#ifdef LAB_PGTBL`, và prototype `void vmprint(pagetable_t);` cũng đã có sẵn ở `kernel/defs.h` dòng 185)*:
    - Dùng các macro ở cuối `kernel/riscv.h` (`PTE_V`, `PTE_R`, `PTE_W`, `PTE_X`, `PTE2PA`, ...), tham khảo `freewalk()`.
    - Dòng đầu in: `page table %p\n`.
    - Duyệt 512 entries, chỉ in các PTE hợp lệ (`PTE_V`), thụt lề theo cấp (`..`, `.. ..`, `.. .. ..`), đúng format đã thống nhất với Giảng viên/TA (`..%d:` theo PDF hoặc ` ..0x%lx:` theo `grade-lab-pgtbl`).
    - Chỉ đệ quy xuống cấp sâu hơn khi PTE là node trung gian (valid và `(pte & (PTE_R | PTE_W | PTE_X)) == 0`).
  - `kernel/exec.c`: chèn `if(p->pid==1) vmprint(p->pagetable);` ngay trước `return argc;`.
- **Kiểm thử:**
  - Khởi động xv6, đối chiếu output `vmprint` của tiến trình `init` (đủ số lượng entry và đúng virtual address).
  - Chạy `pgtbltest` / `make grade` kiểm tra `print_kpgtbl` (nếu dùng format 2024).
- **Báo cáo & Vấn đáp:**
  - Viết mục **4.1.2** và tổng hợp hoàn chỉnh file `page_table/24120184_24120194_24120196_24120211_Report.pdf`.
  - Trả lời câu hỏi đề bài: *"For every leaf page in the vmprint output, explain what it logically contains and what its permission bits are."* (phân tích từng leaf page của tiến trình `init`: text, data/bss, guard page, stack, USYSCALL, TRAPFRAME, TRAMPOLINE + giải mã chi tiết các bit `V/R/W/X/U`).
- **Phối hợp:**
  - Review & approve PR `feat/usyscall` của **Nguyễn Lê Anh Kiên (`24120196`)**.

---

### 3. Lê Công Minh Nhựt (`24120211`) — File System: Large File (Cấu trúc Inode & `bmap()`)
- **Nhánh làm việc:** `feat/largefile-bmap` (tạo từ `fs`)
- **Phạm vi code:**
  - `kernel/fs.h`:
    - Giảm `NDIRECT` từ `12` xuống `11` (giữ nguyên tổng số phần tử `addrs[]` là 13 để **không đổi kích thước `struct dinode` trên đĩa**).
    - Định nghĩa `NDINDIRECT` (`NINDIRECT * NINDIRECT` = `65536`) và cập nhật `MAXFILE` thành `(NDIRECT + NINDIRECT + NDINDIRECT)` (`65803`).
    - Cập nhật `uint addrs[NDIRECT+2];` trong `struct dinode`.
  - `kernel/file.h`:
    - Cập nhật `uint addrs[NDIRECT+2];` trong `struct inode` khớp với `struct dinode`.
  - `kernel/fs.c`:
    - Cập nhật `bmap(struct inode *ip, uint bn)` hỗ trợ **doubly-indirect block** tại `ip->addrs[NDIRECT + 1]`:
      - Trường hợp `bn < NDIRECT`: giữ nguyên (direct blocks `0..10`).
      - Trường hợp `bn < NINDIRECT` (sau khi trừ `NDIRECT`): giữ nguyên (singly-indirect tại `ip->addrs[NDIRECT]`).
      - Trường hợp `bn < NDINDIRECT` (sau khi trừ `NDIRECT + NINDIRECT`):
        - Tính chỉ số cấp 1 (`bn / NINDIRECT`) và cấp 2 (`bn % NINDIRECT`).
        - Cấp phát block doubly-indirect nếu `ip->addrs[NDIRECT + 1] == 0` (trả về `0` nếu `balloc()` thất bại).
        - `bread()` block doubly-indirect; nếu entry cấp 1 bằng `0` thì `balloc()` → **nếu `balloc() == 0` bắt buộc `brelse(bp)` trước khi `return 0;`**, ngược lại ghi vào entry và gọi `log_write(bp)`; sau đó `brelse(bp)`.
        - `bread()` block singly-indirect; nếu entry cấp 2 bằng `0` thì `balloc()` → **nếu `balloc() == 0` bắt buộc `brelse(bp)` trước khi `return 0;`**, ngược lại ghi vào entry và gọi `log_write(bp)`; sau đó `brelse(bp)`.
- **Kiểm thử:**
  - Chạy `make clean` để `mkfs` tạo lại `fs.img` mới với `NDIRECT = 11`.
  - Chạy `bigfile` trong xv6, đảm bảo ghi đủ `wrote 65803 blocks`, `reading bigfile`, `bigfile done; ok`.
- **Báo cáo & Vấn đáp:**
  - Vẽ sơ đồ mối quan hệ `ip->addrs[]` → direct / singly-indirect / doubly-indirect → data blocks, giải thích công thức `256*256 + 256 + 11 = 65803` và cơ chế tính chỉ số trong `bmap()` cho `file_system/24120184_24120194_24120196_24120211_Report.pdf`.
- **Phối hợp:**
  - Thống nhất ngay từ đầu với **Lê Quốc Hưng (`24120184`)** các macro (`NDIRECT = 11`, `NDINDIRECT`, `addrs[NDIRECT+2]`) để cả hai có thể làm song song, và mở PR `feat/largefile-bmap` sớm.
  - Review & approve PR `feat/largefile-itrunc` của **Lê Quốc Hưng (`24120184`)**.

---

### 4. Lê Quốc Hưng (`24120184` — Trưởng nhóm) — File System: Large File (`itrunc()`), Kiểm thử toàn diện & Đóng gói tổng
- **Nhánh làm việc:** `feat/largefile-itrunc` (tạo từ `fs` sau khi `feat/largefile-bmap` được merge, hoặc viết song song theo bộ macro đã thống nhất với Nhựt rồi rebase/merge)
- **Phạm vi code:**
  - `kernel/fs.c`:
    - Cập nhật `itrunc(struct inode *ip)` để giải phóng đầy đủ khi xóa/cắt file có doubly-indirect block (`ip->addrs[NDIRECT + 1]`):
      - `bread()` block doubly-indirect.
      - Duyệt `i = 0 .. NINDIRECT-1`: với mỗi entry singly-indirect khác `0`, `bread()` block đó, duyệt `j = 0 .. NINDIRECT-1` để `bfree()` từng data block khác `0`, `brelse()` block singly-indirect rồi `bfree()` chính block singly-indirect đó.
      - `brelse()` block doubly-indirect, `bfree()` block doubly-indirect và đặt `ip->addrs[NDIRECT + 1] = 0`.
- **Kiểm thử toàn diện:**
  - Xóa `fs.img` (`make clean`), build lại và chạy:
    - `bigfile` → phải đạt `wrote 65803 blocks`, `reading bigfile`, `bigfile done; ok` (mất ~1.5–2 phút).
    - Chạy `bigfile` nhiều lần liên tiếp (tạo/xóa file lớn) để xác nhận `itrunc()` không bị rò rỉ block đĩa hay buffer cache (`brelse()` đủ).
    - Chạy `usertests` (và `usertests -q` qua `make grade`) → phải đạt `ALL TESTS PASSED`.
- **Báo cáo & Đóng gói tổng:**
  - Viết phần `itrunc()`, kết quả kiểm thử (`bigfile`, `usertests`) và hoàn thiện `file_system/24120184_24120194_24120196_24120211_Report.pdf`.
  - Xuất `file_system/24120184_24120194_24120196_24120211.patch` (`git diff fs-base > 24120184_24120194_24120196_24120211.patch`) và `xv6_file_system.zip` (đã `make clean`).
  - Điều phối tiến độ nhóm, xác nhận thắc mắc `vmprint()` với Giảng viên/TA, kiểm tra toàn bộ cấu trúc và gom gói nộp cuối cùng `24120184_24120194_24120196_24120211.zip` nộp lên Moodle.
- **Phối hợp:**
  - Review & approve PR `feat/largefile-bmap` của **Lê Công Minh Nhựt (`24120211`)**.

---

## 4. Quy trình làm việc & Thứ tự thực hiện đề xuất

1. **Chuẩn bị (Ngày 1):**
   - **Hưng (`24120184`)** hỏi xác nhận Giảng viên/TA về format `vmprint()` (`..0:` theo PDF vs ` ..0x...` theo `grade-lab-pgtbl`).
   - **Nhựt (`24120211`)** & **Hưng (`24120184`)** thống nhất bộ macro `NDIRECT = 11`, `NDINDIRECT`, `addrs[NDIRECT+2]` trong `fs.h`/`file.h`.
2. **Giai đoạn 1 — Code song song (Ngày 1–2):**
   - **Kiên (`24120196`)** làm `feat/usyscall` từ `pgtbl`.
   - **Khoa (`24120194`)** làm `feat/vmprint` từ `pgtbl`.
   - **Nhựt (`24120211`)** làm `feat/largefile-bmap` từ `fs`.
   - **Hưng (`24120184`)** viết sẵn `itrunc()` và kịch bản kiểm thử song song.
3. **Giai đoạn 2 — Review & Merge đợt 1 (Ngày 3):**
   - **Kiên** ↔ **Khoa** review & merge 2 PR vào `pgtbl`.
   - **Hưng** review & merge PR `feat/largefile-bmap` của **Nhựt** vào `fs`, sau đó đẩy PR `feat/largefile-itrunc`.
4. **Giai đoạn 3 — Test toàn bộ, Viết Report & Đóng gói (Ngày 4–5):**
   - **Nhựt** review & merge PR `feat/largefile-itrunc` vào `fs`.
   - Chạy kiểm thử các test mục tiêu (`pgtbltest`, `bigfile`, `usertests`, `make grade`).
   - Hoàn thiện 2 file Report PDF (ngắn gọn, không chép source code, trả lời đủ 2 câu hỏi lý thuyết phần Page Table + sơ đồ inode phần File System).
   - **Cả 4 thành viên** đọc chéo code của nhau để chuẩn bị cho buổi **Demo Interview** (vì giảng viên chấm điểm cá nhân dựa trên mức độ hiểu code và đóng góp).

---

## 5. Checklist cấu trúc file nộp bài (Bắt buộc)

```text
24120184_24120194_24120196_24120211.zip
├── page_table/
│   ├── 24120184_24120194_24120196_24120211_Report.pdf
│   ├── 24120184_24120194_24120196_24120211.patch
│   └── xv6_page_table.zip            (đã chạy make clean)
└── file_system/
    ├── 24120184_24120194_24120196_24120211_Report.pdf
    ├── 24120184_24120194_24120196_24120211.patch
    └── xv6_file_system.zip           (đã chạy make clean)
```
