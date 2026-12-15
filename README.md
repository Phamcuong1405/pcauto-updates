# PCAUTO — bản phát hành cập nhật

Repo này chỉ chứa **manifest** và **gói cập nhật** của phần mềm PCAUTO. Không chứa mã nguồn.

- App tự kiểm tra bản mới tại:
  `https://github.com/Phamcuong1405/pcauto/releases/latest/download/update.json`
- Mỗi bản phát hành gồm 2 tệp:
  - `update.json` — manifest đã ký **Ed25519**
  - `pcauto-app-<version>.zip` — gói cập nhật chỉ gồm phần app
- App xác thực **chữ ký** + **SHA-256** trước khi cài; gói sai chữ ký sẽ bị từ chối.

Bộ cài đầy đủ do nhà cung cấp gửi riêng.
