# audio-forge

Công cụ chuyển đổi âm thanh và tách stem miễn phí chạy trong trình duyệt. Âm thanh không bao giờ rời khỏi thiết bị của bạn. Chúng tôi không lưu và không ghi log địa chỉ IP.

Dùng thử: <https://audio-forge.havv-tools.workers.dev>

- Chuyển đổi sang WAV, FLAC, Opus và MP3.
- Tách một bài hát thành 2 stem (giọng hát, nhạc nền) hoặc 4 stem (giọng hát, trống, bass, phần còn lại) bằng HTDemucs, chạy trên GPU của bạn hoặc trên CPU nếu dùng máy tính.

Repo này chỉ gom hai dự án dưới dạng Git submodule, theo đúng cấu trúc thư mục trong workspace của tác giả. Mã nguồn nằm trong các repo submodule:

| Đường dẫn | Repo | Nội dung |
|---|---|---|
| `rust/apps/audio-forge` | [havv-workspaces/rust-audio-forge](https://github.com/havv-workspaces/rust-audio-forge) | Lõi Rust (đọc thông tin, giải mã, đổi tần số mẫu, mã hoá), binding WebAssembly, bộ mã hoá MP3 và Worker Cloudflare đếm định dạng ẩn danh |
| `react/apps/audio-forge` | [havv-workspaces/react-audio-forge](https://github.com/havv-workspaces/react-audio-forge) | Giao diện React: chuyển đổi và tách stem trong Web Worker |

Con trỏ submodule ở đây được cập nhật bằng tay, nên có thể chậm hơn nhánh `dev` của từng repo.

[English](README.md)

## Clone

```sh
git clone --recurse-submodules https://github.com/havv-workspaces/audio-forge.git
# nếu đã clone mà chưa có submodule:
git submodule update --init
```

Phần Rust build được độc lập. Giao diện còn cần một thư viện dùng chung riêng tư, nên không build được chỉ từ các repo này. Chi tiết, định dạng và giới hạn: xem README của từng repo.

## Giấy phép

MIT cho mã ở đây và ở hai repo. Model và bộ mã hoá MP3 có giấy phép riêng (HTDemucs: MIT; LAME: GNU LGPL).
