**Tiếng Việt** · [English](#contributing-english)

# Đóng góp

Mọi trao đổi dùng tiếng Việt hoặc tiếng Anh đều được.

## Quy tắc quan trọng nhất: sạch nguồn gốc

BIOS này chỉ có giá trị khi **không chứa gì của Sony**. Vì vậy:
- Không gửi mã, dữ liệu, bảng hay chuỗi chép hoặc dịch ngược từ BIOS, kernel, module IOP hay SDK chính thức của Sony.
- Không đính kèm BIOS dump, file game hay link tải chúng trong issue và pull request.
- Được dùng: tài liệu công khai, mã nguồn mở của [ps2sdk](https://github.com/ps2dev/ps2sdk) để biết giao diện (số syscall,
  bố cục struct), mã nguồn PCSX2 để biết phần cứng giả lập làm gì, và việc quan sát game chạy trong giả lập.
  Ghi nguồn tham khảo trong pull request. Không chép mã từ các nguồn đó.

## Báo kết quả chạy game

Mở issue, ghi: game và mã đĩa (ví dụ `SLUS-21575`), core và bản (ví dụ gamecenter-ps2 v0.1.0, hay LRPS2 bản ngày nào),
máy, game chạy tới đâu, và log của core (các dòng bắt đầu bằng `kernel:`, `IOP:`, `GCIOP:`, `EELOAD:` là nhật ký của BIOS).

## Gửi thay đổi

1. Dựng bằng `./build.ps1 -Zig <zig>` (Zig 0.17.1). Bản dựng phải qua `-Werror`.
2. Thử với game thật, và với chương trình tự thử `src/ee_selftest.c` nếu đụng tới kernel EE.
   `test/runcore.c` chạy core không cần giao diện (xem README).
3. Ghi trong pull request: syscall / module nào, game nào đã thử, kết quả trước và sau.

Mã mới theo kiểu đang có: C freestanding, không thư viện chuẩn, chú thích giải thích *vì sao*. File mới mở đầu bằng
`SPDX-License-Identifier: Apache-2.0`. Đóng góp vào repo này theo giấy phép Apache-2.0.

---

# Contributing (English)

[Tiếng Việt](#đóng-góp) · **English**

Vietnamese or English are both fine.

## The most important rule: clean provenance

This BIOS is only worth anything if it **contains nothing from Sony**. So:
- Do not submit code, data, tables or strings copied or disassembled from Sony's BIOS, kernel, IOP modules or official SDK.
- Do not attach BIOS dumps, game files or links to them in issues and pull requests.
- Allowed: public documentation, the open-source [ps2sdk](https://github.com/ps2dev/ps2sdk) for interfaces (syscall
  numbers, struct layouts), PCSX2 source for what the emulated hardware does, and observing games run in an emulator.
  Name your references in the pull request. Do not copy code from them.

## Reporting how a game runs

Open an issue with: game and disc code (e.g. `SLUS-21575`), core and version (e.g. gamecenter-ps2 v0.1.0, or LRPS2 of
which date), device, how far the game gets, and the core log (lines starting with `kernel:`, `IOP:`, `GCIOP:`, `EELOAD:` come from the BIOS).

## Sending changes

1. Build with `./build.ps1 -Zig <zig>` (Zig 0.17.1). The build must pass `-Werror`.
2. Test with real games, and with the self-test `src/ee_selftest.c` when touching the EE kernel.
   `test/runcore.c` runs a core headless (see README).
3. In the pull request, say which syscall / module, which games you tried, and results before and after.

New code follows the existing style: freestanding C, no standard library, comments that explain *why*. New files start
with `SPDX-License-Identifier: Apache-2.0`. Contributions to this repository are under the Apache-2.0 license.
