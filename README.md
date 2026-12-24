[![Build](https://github.com/2ez4gcx/gamecenter-ps2-bios/actions/workflows/build.yml/badge.svg)](https://github.com/2ez4gcx/gamecenter-ps2-bios/actions/workflows/build.yml) [![Release](https://img.shields.io/github/v/release/2ez4gcx/gamecenter-ps2-bios?include_prereleases)](https://github.com/2ez4gcx/gamecenter-ps2-bios/releases) [![Downloads](https://img.shields.io/github/downloads/2ez4gcx/gamecenter-ps2-bios/total)](https://github.com/2ez4gcx/gamecenter-ps2-bios/releases) [![License](https://img.shields.io/github/license/2ez4gcx/gamecenter-ps2-bios)](LICENSE)

**Tiếng Việt** · [English](#english)

# Game Center PS2 BIOS

BIOS thay thế cho trình giả lập PlayStation 2, viết lại từ đầu, **không chứa mã hay dữ liệu nào của Sony**.
Dùng với core PCSX2 (libretro, ví dụ LRPS2) để chơi game PS2 mà không cần BIOS dump từ máy thật.
Đây là BIOS mà [Game Center](https://github.com/2ez4gcx/game-center-retro-launcher) dùng cho PS2 trên Android.
Core PS2 cho Android đã gói sẵn BIOS này: [gamecenter-ps2](https://github.com/2ez4gcx/gamecenter-ps2).

> **Tình trạng: thử nghiệm.** Mới chạy thử với **một** game (Naruto Ultimate Ninja 2, bản Mỹ). Game khác có thể
> chưa chạy, nhất là game nạp module từ `rom0:` của BIOS gốc (thẻ nhớ, tay cầm).

## Tải về

File `gamecenter-ps2-bios.bin` (4 MB) ở mục [Releases](../../releases). Đặt vào thư mục BIOS của core
(`<thư mục system>/pcsx2/bios/`) rồi chọn nó trong thiết lập BIOS của core (`pcsx2_bios=gamecenter-ps2-bios.bin`).
Nên bật khởi động nhanh (`pcsx2_fastboot=enabled`): BIOS này không có màn hình khởi động hay trình duyệt thẻ nhớ.

## Kết quả đo

Game Naruto Ultimate Ninja 2, core LRPS2 có các bản vá của Game Center, dựng hình phần mềm. Tốc độ đo theo lượng tiếng
core phát ra, 100% = máy thật. So với core Play! (tự giả lập BIOS) trên cùng máy, cùng game:

| Máy | Cảnh | Core PCSX2 + BIOS này | Play! |
|---|---|---|---|
| Galaxy Tab S9 (Snapdragon 8 Gen 2) | Phim, tiêu đề, trận đấu 3D | 100%, 60 khung hình/giây | 60–72% ở phim, rồi sập khi vào trận (2/2 lần) |
| Galaxy Note 9 (Exynos 9810) | Logo, phim, tiêu đề | 94–100% | 15–25% |
| Galaxy Note 9 | Trận đấu 3D | 45–81% | 15–25% |
| Máy ảo Android x86_64 | Trận đấu 3D | 72–101% | 14–17% |

Trên máy tính (`pcsx2_libretro.dll`), game chạy qua phim mở đầu, menu, cắt cảnh và trận đấu 3D, 12000 khung hình không sập.

**Core LRPS2 từ 11/12/2026 cần BIOS này bản sau v0.1.0.** Từ commit `ab44b17e`, core chỉ ánh xạ bộ nhớ theo bảng TLB như máy
thật; v0.1.0 chưa khai báo RAM, thanh ghi và ROM trong đó nên mọi game đứng ở màn hình đen. Đã thử lại với core bản
24/12/2026. GetBackers (bản Nhật) chưa chạy được: IOPRP trên đĩa không kèm module `SYSMEM` và BIOS này cũng chưa có.

## Những gì đã có

| Phần | Tình trạng |
|---|---|
| Ảnh ROM (bảng thư mục, `RESET`, `ROMVER`) | xong |
| Kernel EE: ngoại lệ, luồng, semaphore, ngắt INTC / DMAC, `SetSyscall` | chạy được, tự thử đạt |
| Kernel EE: SIF, TLB, hẹn giờ (`SetAlarm`), `LoadExecPS2`, `ResetEE` | chạy được với game (ResetEE chưa có game thử) |
| Kernel EE: `SetCPUTimer`, DECI2, chế độ PS1 | chưa có (chỉ trả về 0) |
| Trình nạp game (EELOAD): ISO 9660, `SYSTEM.CNF`, nạp ELF | chạy được |
| IOP: khởi động, SIF / RPC, khởi động lại bằng IOPRP của game | chạy được với game |
| Module IOP của BIOS: GCIOP (intrman, dmacman, heaplib, secrman), GCVBLANK, GCSIFINI | chạy được; secrman là bản giả |
| Module `rom0:` khác của BIOS gốc (thẻ nhớ, tay cầm, CDVD...) | chưa có; game phải tự mang theo trong IOPRP |

Chương trình tự thử `src/ee_selftest.c` (chạy ở chế độ người dùng, chỉ gọi kernel qua syscall) đạt 28 phép kiểm.

## Dựng

Cần [Zig](https://ziglang.org/) (đã thử 0.17.1): script dùng `zig cc`, `zig ld.lld`, `zig objcopy` với đích
`mipsel-freestanding`. Bản LLVM chính thức cho Windows không có đích MIPS nên không dùng được. Script viết bằng PowerShell
(chạy được bằng `pwsh` trên Linux / macOS).

```powershell
./build.ps1 -Zig <đường dẫn zig.exe>
```

Kết quả: `out/gamecenter-ps2-bios.bin`. Bản dựng lặp lại được: cùng mã nguồn và cùng bản Zig cho ra file giống hệt từng byte
với file trong Releases.

## Cấu trúc

```
src/
  reset.S, reset.ld        mã chạy đầu tiên (cả EE và IOP bắt đầu ở 0xBFC00000)
  ee_*.c / ee_*.S          kernel EE (chạy trong RAM ở 0x80001000 như máy thật), nhật ký, tự thử
  eeload*.c / .S / .ld     trình nạp game
  iop_boot.c, iop_reboot.c khởi động IOP, khởi động lại bằng IOPRP
  iop_gc*.c / .S           module IOP của BIOS
test/
  runcore.c                trình chạy core libretro không giao diện (Windows, Android qua adb shell)
  irxinfo.c                đọc bảng nhập / xuất của module IRX
  mipsdis.py               trình dịch ngược MIPS tối giản
build.ps1                  dựng ROM 4 MB
```

## Thử không cần giao diện

`test/runcore.c` nạp core libretro, chạy một số khung hình và in log của core cùng nhật ký của BIOS (BIOS ghi chữ vào RAM ở
địa chỉ vật lý 0x60000, vì core bản libretro không in cổng nối tiếp của EE). Cần `libretro.h`
([libretro-common](https://github.com/libretro/libretro-common)).

```
runcore <core> <thư mục system> <thư mục save> <số khung> [game|-] [ảnh.bmp|-] "pcsx2_bios=gamecenter-ps2-bios.bin" ...
```

Tham số thêm: `fps=<N>` in tốc độ mỗi N khung; `save=<khung>:<file>` / `load=<file>` ghi / nạp trạng thái máy;
`shots=<N>` chụp hình mỗi N khung; `press=<nút>@<khung>` bấm nút; `gl=1` (Android) cấp ngữ cảnh OpenGL ES 3 không màn hình.

Dựng cho Android bằng NDK rồi chạy trong `/data/local/tmp` qua `adb shell`:

```
<NDK>/toolchains/llvm/prebuilt/<máy>/bin/clang --target=aarch64-linux-android29 -O1 -I<thư mục chứa libretro.h> -o runcore test/runcore.c -ldl -lEGL -lGLESv3
```

## Ghi chú kỹ thuật

- **Kernel chạy trong RAM, vòng lặp rỗi ở 0x81FC0.** Bộ dịch mã arm64 của core PCSX2 chỉ tua vòng lặp rỗi ở đúng địa chỉ của
  kernel máy thật và chỉ hoãn kiểm tra sự kiện cho mã trong RAM. Kernel chạy thẳng từ ROM khiến mọi cảnh chỉ đạt 10–22 khung
  hình/giây trên Note 9.
- `SetGsCrt` phải lập trình SMODE1 / SYNCV thì bit FIELD của GS mới đổi (không thì phim không hiện).
- `SetVSyncFlag` chỉ ghi cờ một lần rồi quên con trỏ: game đưa địa chỉ biến cục bộ, ghi mãi sẽ đè ngăn xếp luồng khác.
- Thư viện trong game tự cài syscall bằng `SetSyscall`, chép mã kernel của nó vào 0x80075000 / 0x80076000 và dò bộ nhớ kernel
  để tìm bảng syscall; kernel này đã chạy được các bước đó.
- Các bản vá core giúp đạt tốc độ trên điện thoại (lỗi đứng máy ở cảnh 3D của bộ dịch mã arm64, OpenGL trên Mali, cho EE chạy
  trước, bỏ khung hình khi chậm) là mã sửa từ PCSX2 nên theo giấy phép GPL và nằm ở repo Game Center (`android/lrps2`), không ở đây.

## Nguồn tham khảo và nguồn gốc mã

Mã trong repo này viết lại từ đầu, không lấy gì từ BIOS của Sony.
Dữ kiện về giao diện (số hiệu syscall, số thứ tự hàm của từng thư viện IOP, bố cục struct, thủ tục khởi động vào SYSMEM và
LOADCORE) lấy từ tài liệu và mã nguồn mở của [ps2sdk](https://github.com/ps2dev/ps2sdk) (AFL 2.0), không chép mã.
Hành vi phần cứng giả lập đối chiếu với mã nguồn PCSX2 (GPL), không chép mã. Xem [NOTICE](NOTICE).

PlayStation và PS2 là nhãn hiệu của Sony Interactive Entertainment. Dự án này không liên quan và không được Sony chứng nhận.

## Giấy phép

[Apache License 2.0](LICENSE). Bản quyền © 2026 Khuong Doan ([khuongdoan.com](https://khuongdoan.com/)).
Khi phân phối lại (kể cả đóng vào trình giả lập hay ứng dụng khác), phải kèm file [LICENSE](LICENSE) và [NOTICE](NOTICE).

---

# English

[Tiếng Việt](#game-center-ps2-bios) · **English**

A replacement BIOS for PlayStation 2 emulators, written from scratch, **containing no Sony code or data**. Use it with a
PCSX2 libretro core (e.g. LRPS2) to play PS2 games without a BIOS dumped from a real console. This is the BIOS that
[Game Center](https://github.com/2ez4gcx/game-center-retro-launcher) uses for PS2 on Android.
An Android PS2 core with this BIOS bundled: [gamecenter-ps2](https://github.com/2ez4gcx/gamecenter-ps2).

> **Status: experimental.** Tested with **one** game only (Naruto Ultimate Ninja 2, USA). Other games may not run yet,
> especially those that load the original BIOS's `rom0:` modules (memory card, controller).

**Download:** `gamecenter-ps2-bios.bin` (4 MB) from [Releases](../../releases). Put it in the core's BIOS folder
(`<system dir>/pcsx2/bios/`), select it (`pcsx2_bios=gamecenter-ps2-bios.bin`) and enable fast boot
(`pcsx2_fastboot=enabled`); there is no boot screen or memory card browser.

**Results** (Naruto Ultimate Ninja 2, patched LRPS2 core, software renderer, speed measured from audio output,
100% = real hardware), compared with the Play! core on the same device:

| Device | Scene | PCSX2 core + this BIOS | Play! |
|---|---|---|---|
| Galaxy Tab S9 (Snapdragon 8 Gen 2) | Movies, title, 3D match | 100%, 60 fps | 60–72% in movies, then crashes entering the match (2/2) |
| Galaxy Note 9 (Exynos 9810) | Logos, movies, title | 94–100% | 15–25% |
| Galaxy Note 9 | 3D match | 45–81% | 15–25% |
| Android x86_64 emulator | 3D match | 72–101% | 14–17% |

**LRPS2 cores from 2026-12-11 on need a version of this BIOS newer than v0.1.0.** Since commit `ab44b17e` the core maps memory
only through the TLB, as a real console does; v0.1.0 did not map RAM, registers and ROM there, so every game stayed on a
black screen. Retested on a desktop with the core of 2026-12-24. GetBackers (Japan) does not run yet: its IOPRP image has no
`SYSMEM` module and neither does this BIOS.

**Building:** requires [Zig](https://ziglang.org/) (tested with 0.17.1); run `./build.ps1 -Zig <path to zig>`. The output
is `out/gamecenter-ps2-bios.bin`; the build is reproducible (byte-identical to the release file).

**Testing:** `test/runcore.c` is a headless libretro runner (Windows, or Android via `adb shell`) that prints the core log and
the BIOS log (written to RAM at physical address 0x60000). See the Vietnamese section above for its options.

**Provenance:** all code here is original. Interface facts (syscall numbers, IOP export ordinals, struct layouts, the
SYSMEM/LOADCORE boot protocol) come from the documentation and open-source code of
[ps2sdk](https://github.com/ps2dev/ps2sdk) (AFL 2.0); hardware behavior was checked against the PCSX2 source (GPL). No code
was copied from either, and nothing was taken from Sony's BIOS. See [NOTICE](NOTICE). PlayStation and PS2 are
trademarks of Sony Interactive Entertainment; this project is not affiliated with or endorsed by Sony.

**License:** [Apache License 2.0](LICENSE). Copyright © 2026 Khuong Doan ([khuongdoan.com](https://khuongdoan.com/)).
Redistributions, including bundling in other emulators or apps, must include [LICENSE](LICENSE) and [NOTICE](NOTICE).
