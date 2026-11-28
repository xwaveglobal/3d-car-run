# 3d-car-run: lịch sử trước khi chuyển sang DEV2-97

Viết ngày 29/11/2026 bởi Clo Mua (theo brief chuyển dự án của Clo Andy, andy "ok chuyển" 29/11).

## Là gì, chạy ở đâu
- 3D Car Run: game đua xe 3D bối cảnh miền Tây (Three.js, TypeScript, Vite). Có hai bản:
  - Bản web H5: chạy trên web và portal (Playgama, qua xwave-port).
  - Gói native TikTok Minis: nằm trong `tiktok/`, dùng HS SDK 1.1.2 với kit chép trong `hs-sdk/`.
- Repo tách ra từ Sky Roadster v4.6.1, xem nhánh remote `archive/sky-roadster-v4.6.1`.
- Trước đây: máy HUB Windows .110, `D:\Workspace\git\3d-car-run`. Bản Windows vẫn giữ nguyên.
- Nay: VM DEV2-97 (192.168.6.72), `/home/dev/projects/3d-car-run`.
  - Thread Clo VT, unit `claude-rc-proj@3d-car-run`.
  - Nhánh đang checkout: **desk-gama**.
- Worktree `3d-car-run-v4` (nhánh `v4.0`) đi chung `.git` với repo này. Trên VM nó nằm ở `/home/dev/projects/3d-car-run-v4`,
  metadata worktree đã đổi sang đường dẫn VM. Worktree này có ghi chú HISTORY riêng.
- GitHub: `xwaveglobal/3d-car-run`.

## Nhánh chính
| Nhánh | Nội dung |
|---|---|
| `main` | v1.0.x (đến v1.0.9 + build `--web` tách asset). Trùng origin. |
| `v4.0` | v4.0.x: bản native TikTok (worktree 3d-car-run-v4). |
| `feat/portal-hooks-v4` | Hook portal web (`window.__PORTAL__`) trên v4.0.2, phục vụ xwave-port / Playgama. Trùng origin. |
| `desk-gama` | Tách từ portal-hooks-v4: layout desktop / tablet / màn lớn, logo nét hơn. Commit mới nhất 29/10. |
| `handoff/sanitized/...` | Bản đã làm sạch để bàn giao. |

## Dòng thời gian
- 22-23/10/2026, giai đoạn Sky Roadster:
  - v2.2 đến v2.3.0: thêm tài khoản và lưu cloud.
  - v4.0.1 đến v4.6.1: nâng cấp đồ họa 3D (xe XWAVE X1, đường procedural, VFX).
- 24/10: tạo repo mới, ra v1.0.0 "3D CAR RUN", sau đó v1.0.1 đến v1.0.9 theo các vòng góp ý của andy (key art Home, âm nhạc
  miền Tây, nhiệm vụ…).
- 25-26/10: các bản v4.0.0 đến v4.0.2 trên nhánh `v4.0`:
  - Chuyển sang game native TikTok.
  - Giảm tải: game.js từ 2.84 MB xuống 1.23 MB.
  - Sửa độ ổn định, phần thưởng Entry / Launch.
- 29/10: v4.0.3 (đồ họa chỉ còn MED/HI, nút Language), hook portal, sửa nút Play trên web, layout desktop (desk-gama).
- 28-29/11: thêm thẻ dự án và AI Flow trên desk-gama / v4.0. Chuyển sang DEV2-97.

## Đã xong
- Bản web và native chơi được. Native v5.0.0 qua `check:tiktok` với 0 lỗi, 0 cảnh báo (docs/native-v5).
- Typecheck và 15 bộ test đều đạt. Test Playgama của xwave-port đạt 39/39 trên desk-gama.

## Còn làm / bị chặn (andy cần quyết)
- desk-gama:
  - Chưa kiểm bản native TikTok trên nhánh này.
  - Chưa thử trên tablet thật.
  - andy cần tự test trên Playgama.
- Chọn nhánh nào làm bản phát hành: desk-gama / feat/portal-hooks-v4 / v4.0. Có gộp chúng về `main` không? Phần này andy quyết.
- `desk-gama` và `v4.0` mỗi nhánh đi trước origin 1 commit (commit thẻ AI Flow). Máy chủ sẽ đồng bộ commit từ VM lên GitHub.
- Gamekit 3.3.0 (kit hiện dùng là 1.1.2): có nâng cấp không?

## Quyết định của andy
- "Main sẽ là 1.0.1".
- Home dùng đúng key art.
- Bản v4 là native TikTok.
- AI Flow 29/11: thread chính Clo VT điều phối; Code + Review = Clo Mua; Graphic = Coco Andy.

## Ghi chú kỹ thuật (không có trong repo)
- Các thư mục không chép sang VM, cần build lại hoặc cài lại:
  - `node_modules` (chạy `npm install`).
  - `dist-web/` (bản build web, chạy lại `npm run build`).
  - `tiktok-tiktok.zip` có chép, nhưng nó là file gitignore, không thuộc git.
- `server/` là server tài khoản cũ (cổng 8787). Server cần secret OAuth / Resend, nhưng trên Windows không có .env và không có
  file nào được chép. Server không chạy trên VM.
- `CarRun3D-Dev.bat` và `scripts/*.ps1` chỉ dùng trên Windows.
- Test portal cần repo `D:\Workspace\git\xwave-port`. Repo này **chưa chuyển** sang VM.
- Một số script art (`scripts/native-images.py`…) có thể dùng đường dẫn Windows, cần kiểm khi chạy trên VM.

## Nguồn
- Thread riêng: c27455c5.
- Kèm theo các thread điều phối có cwd `C:\Users\binhy` nhắc tên dự án.
- Tổng cộng 39 file đã chép vào `~/.claude-3/projects/-home-dev-projects-3d-car-run/`, cwd đã đổi, sha256 khớp.
- docs/PROGRESS.md, README.md, docs/native-v5/README.md, git log các nhánh.
