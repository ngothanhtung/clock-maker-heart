# The Clockmaker's Heart

> *Rebuild a sleeping giant, one gear at a time.*
>
> Đánh thức một người khổng lồ đang ngủ, từng bánh răng một.

**The Clockmaker's Heart** là game giải đố cơ khí 3D chạy trực tiếp trên trình duyệt. Người chơi vào bên trong một automaton khổng lồ đã ngủ yên suốt một thế kỷ, sửa lần lượt các cơ quan bằng cách lắp bánh răng, truyền chuyển động và điều chỉnh đúng chiều quay hoặc tốc độ yêu cầu.

Toàn bộ game được đóng gói trong **một file `index.html` duy nhất**: mã JavaScript, Three.js, shader, giao diện, mô hình 3D, vật liệu và âm thanh đều nằm trong file này. Dự án không cần cài dependency, không có bước build và không tải asset từ bên ngoài khi chạy.

---

## Mục lục

- [The Clockmaker's Heart](#the-clockmakers-heart)
  - [Mục lục](#mục-lục)
  - [Chạy game](#chạy-game)
  - [Nội dung game](#nội-dung-game)
  - [Cách chơi](#cách-chơi)
    - [Mục tiêu](#mục-tiêu)
    - [Quy tắc bánh răng](#quy-tắc-bánh-răng)
    - [Di chuyển bánh răng](#di-chuyển-bánh-răng)
    - [Chấm điểm](#chấm-điểm)
  - [Các chamber](#các-chamber)
  - [Điều khiển](#điều-khiển)
    - [Chuột và cảm ứng](#chuột-và-cảm-ứng)
    - [Bàn phím](#bàn-phím)
  - [Tech stack](#tech-stack)
  - [Kiến trúc và kỹ thuật](#kiến-trúc-và-kỹ-thuật)
    - [Mô phỏng truyền động](#mô-phỏng-truyền-động)
    - [Đồ họa procedural](#đồ-họa-procedural)
    - [Hậu kỳ và hiệu năng](#hậu-kỳ-và-hiệu-năng)
    - [Âm thanh thích ứng](#âm-thanh-thích-ứng)
    - [Giao diện responsive](#giao-diện-responsive)
  - [Lưu tiến trình](#lưu-tiến-trình)
  - [Debug trong trình duyệt](#debug-trong-trình-duyệt)
  - [Lưu ý khi phát triển](#lưu-ý-khi-phát-triển)

---

## Chạy game

Game cần trình duyệt hiện đại hỗ trợ **WebGL 2** và **Web Audio API**. Chrome, Edge, Firefox hoặc Safari phiên bản mới đều phù hợp.

```bash
# Cách 1: mở trực tiếp trên macOS
open index.html

# Cách 2: chạy bằng static server
python3 -m http.server 8000

# Sau đó mở
# http://localhost:8000
```

Có thể dùng bất kỳ static server nào khác, ví dụ:

```bash
npx serve .
```

Âm thanh chỉ bắt đầu sau click, chạm hoặc nhấn phím đầu tiên để tuân thủ chính sách autoplay của trình duyệt.

---

## Nội dung game

Bạn là một người thợ đồng hồ nhỏ bé đã chui vào qua khe hở ở cổ tay của một automaton khổng lồ. Cỗ máy này không phải do bạn tạo ra, nhưng sau khi lần theo từng trục quay, lò xo và bánh răng, bạn có thể khiến nó hoạt động trở lại.

Từ bản đồ 3D của automaton, người chơi lần lượt mở khóa và sửa **7 chamber**:

1. **The Hand** — nối chuyển động tới các ngón tay.
2. **The Arm** — điều khiển đúng chiều gập của khuỷu tay.
3. **The Eye** — giảm tốc và truyền chuyển động lên tầng bánh răng phía trên.
4. **The Lungs** — làm hai ống bễ chuyển động ngược pha.
5. **The Voice** — vượt qua hàng chốt chắn và tạo hai tốc độ khác nhau.
6. **The Spine** — xử lý một vòng truyền động dễ bị khóa cứng.
7. **The Heart** — đồng bộ ba chamber ở ba nhịp quay riêng để đánh thức toàn bộ cỗ máy.

Mỗi chamber giới thiệu thêm một quy tắc cơ khí, sau đó kết hợp chúng ở các câu đố tiếp theo. Khi hoàn thành một chamber, bộ phận tương ứng trên mô hình automaton sẽ thức tỉnh và bản đồ mở đường đến thử thách mới.

---

## Cách chơi

### Mục tiêu

Kéo bánh răng từ khay ở cuối màn hình lên các lỗ trống trên bảng sao cho chuyển động từ **bánh dẫn động** tới được mọi **đầu ra**. Tùy màn chơi, đầu ra có thể yêu cầu:

- chỉ cần nhận được chuyển động;
- quay đúng chiều kim đồng hồ hoặc ngược chiều kim đồng hồ;
- đạt đúng tốc độ RPM;
- đồng thời thỏa mãn nhiều đầu ra khác nhau.

Các đồng hồ ở góc màn hình cập nhật trạng thái và RPM theo thời gian thực. Câu đố hoàn thành khi tất cả đầu ra duy trì đúng trạng thái trong một khoảng ngắn mà hệ bánh răng không bị kẹt.

### Quy tắc bánh răng

- Hai bánh răng chạm răng sẽ quay **ngược chiều nhau**.
- Tỷ lệ tốc độ phụ thuộc số răng: bánh lớn quay chậm hơn bánh nhỏ.
- Bánh răng đặt cùng một trục ở hai tầng sẽ quay cùng nhau và có thể dùng để đổi tỷ số truyền.
- Một bánh lớn đặt trên bánh nhỏ có thể vươn qua chướng ngại vật ở tầng thấp.
- Chốt kim loại chặn bánh răng ở tầng dưới nhưng không nhất thiết chặn tầng trên.
- Một vòng khép kín có số quan hệ đảo chiều không phù hợp sẽ bị **seized** và dừng toàn bộ cụm truyền động.
- Hai nguồn dẫn động ép cùng một cụm quay ở tốc độ không tương thích cũng làm cơ cấu kẹt.

Khi vị trí không hợp lệ, game cho biết nguyên nhân như va vào bánh bên cạnh, vướng chốt, trục đã kín hoặc một bánh khác đang nằm phía trên.

### Di chuyển bánh răng

- Kéo một bánh từ **Gear tray** và thả vào lỗ hợp lệ.
- Kéo bánh đã đặt để chuyển nó sang vị trí khác.
- Kéo bánh trở lại khay để loại khỏi bảng.
- Muốn lấy bánh ở tầng dưới, phải nhấc bánh đang chồng phía trên trước.
- Có thể kéo nền để dịch camera và dùng con lăn hoặc thao tác pinch để phóng to/thu nhỏ.

### Chấm điểm

Mỗi chamber chấm từ **1 đến 3 sao** dựa trên số bánh răng đã dùng so với chỉ số **Par**:

| Kết quả | Số sao |
|---|---:|
| Không vượt Par | 3 |
| Vượt Par 1 bánh | 2 |
| Vượt Par từ 2 bánh trở lên | 1 |

Game luôn giữ lại thành tích sao cao nhất của từng chamber.

---

## Các chamber

| Chamber | Kích thước bảng | Par | Khái niệm chính |
|---|---:|---:|---|
| The Hand | 9 × 7 | 1 | Nối hai bánh răng bằng một bánh trung gian |
| The Arm | 11 × 11 | 3 | Đếm số lần đảo chiều trong chuỗi truyền động |
| The Eye | 11 × 11 | 2 | Tỷ số truyền và bánh răng đồng trục hai tầng |
| The Lungs | 11 × 11 | 4 | Một nguồn dẫn động cấp cho nhiều đầu ra |
| The Voice | 11 × 9 | 5 | Vượt chốt chắn và tạo nhiều tốc độ RPM |
| The Spine | 11 × 11 | 3 | Tránh vòng bánh răng khóa cứng, ăn khớp theo đường chéo |
| The Heart | 11 × 11 | 6 | Tổng hợp tỷ số truyền, tầng bánh răng và ba tốc độ đồng thời |

Các cỡ bánh răng dựa trên bán kính đơn vị; số răng được tính theo công thức `teeth = radius × 16`. Vì vậy game có các bánh 16, 24, 32, 40 và 48 răng.

---

## Điều khiển

### Chuột và cảm ứng

| Thao tác | Chức năng |
|---|---|
| Kéo bánh răng | Đặt, di chuyển hoặc trả bánh về khay |
| Kéo trên vùng trống | Dịch góc nhìn của bảng |
| Cuộn chuột | Phóng to/thu nhỏ |
| Kéo trên bản đồ automaton | Xoay mô hình |
| `Shift` + kéo hoặc chuột phải trên bản đồ | Dịch góc nhìn theo chiều dọc |
| Pinch bằng hai ngón | Phóng to/thu nhỏ trên thiết bị cảm ứng |

### Bàn phím

| Phím | Chức năng |
|---|---|
| `Enter` | Bắt đầu, vào chamber đang chọn hoặc chuyển sang màn tiếp theo |
| `Esc` | Quay lại màn trước / đóng hộp thoại |
| `←` `↑` `→` `↓` | Chọn chamber trên bản đồ |
| `Z` | Hoàn tác thao tác đặt bánh gần nhất |
| `R` | Xóa toàn bộ bánh đã đặt trong chamber hiện tại |
| `H` | Hiện gợi ý |
| `M` | Bật/tắt âm thanh |
| `Tab` | Di chuyển giữa các nút trong hộp thoại xác nhận |

---

## Tech stack

| Thành phần | Công nghệ |
|---|---|
| Ngôn ngữ | JavaScript thuần, CSS và HTML |
| Đồ họa 3D | **Three.js r180** được bundle trực tiếp + **WebGL 2** |
| Shader | GLSL tùy biến thông qua `ShaderMaterial` và `onBeforeCompile` |
| Hậu kỳ | HDR render target, bloom, depth of field, ambient occlusion, vignette, chromatic effect và color grading |
| Âm thanh | **Web Audio API**, tổng hợp bằng oscillator/noise; không dùng file audio ngoài |
| UI | DOM + CSS, SVG inline và Canvas 2D cho biểu tượng bánh răng |
| Lưu trữ | `localStorage` |
| Input | Pointer Events, wheel, touch gesture và keyboard |
| Build / dependency runtime | Không có; chỉ cần `index.html` |

---

## Kiến trúc và kỹ thuật

Mặc dù được phát hành dưới dạng bundle minify trong một thẻ `<script>`, game vẫn thể hiện rõ các hệ thống độc lập sau.

### Mô phỏng truyền động

- Bảng chơi lưu các bánh dẫn động, bánh cố định, bánh đầu ra và bánh do người chơi đặt.
- Quan hệ ăn khớp được dựng thành các nhóm truyền động; góc quay, tốc độ góc và tỷ số của mỗi bánh được lan truyền qua graph.
- Bộ giải phát hiện xung đột tốc độ, xung đột pha, vòng khóa, hai driver đối nghịch và đầu ra chưa đạt tốc độ.
- Các đầu ra RPM có dung sai và thời gian giữ ngắn, tránh việc câu đố hoàn thành do trạng thái tức thời.
- Logic gameplay tách khỏi biểu diễn 3D, giúp cùng một trạng thái điều khiển được HUD, animation và âm thanh.

### Đồ họa procedural

- Automaton, chamber, bảng máy, bánh răng, trục, đinh tán, dây xích và các chi tiết cơ khí đều được dựng bằng code.
- Hình học bánh răng có nhiều kiểu nan, số răng và mức chi tiết khác nhau; mesh được tái sử dụng và instancing ở các cụm nền.
- Vật liệu đồng thau, đồng đỏ, thép xanh, sắt đen, kính và ruby dùng normal/roughness texture sinh procedural.
- Shader bổ sung xước tròn, patina, dầu trong rãnh, mòn ở mép răng, anisotropy và ánh sáng phát quang.
- Camera chuyển cảnh giữa màn tiêu đề, bản đồ automaton, chamber và cảnh thưởng sau khi sửa xong một cơ quan.

### Hậu kỳ và hiệu năng

- Scene được render qua pipeline hậu kỳ có bloom, DOF, AO và các hiệu ứng màu.
- Game tự điều chỉnh render scale theo thời gian khung hình; khi cần còn hạ mức chi tiết hình học từ `high` xuống `med` hoặc `low`.
- Người chơi có thể chọn **Low / Medium / High** ngay ở màn hình tiêu đề.
- Mức Low tắt hoặc giản lược các hiệu ứng đắt tiền và giảm chi tiết vật liệu.
- Có xử lý mất/khôi phục WebGL context và fallback khi pipeline hậu kỳ không khả dụng.

### Âm thanh thích ứng

- Tiếng click UI, bánh răng ăn khớp, cơ cấu bị kẹt, tia lửa và nhịp tim được tổng hợp tại runtime.
- Nhạc thay đổi theo tiến trình sửa automaton, chuyển từ màu sắc Dorian sang major khi cỗ máy thức tỉnh.
- Nhịp tim cuối game đồng bộ với animation và cường độ bloom.
- Audio context tự suspend khi tab bị ẩn và resume khi người chơi quay lại.

### Giao diện responsive

- Bố cục hỗ trợ desktop, tablet, điện thoại ngang và safe-area của thiết bị có tai thỏ.
- Touch dùng cùng Pointer Events với chuột; thao tác kéo có độ bù để ngón tay không che bánh răng đang đặt.
- UI có nhãn ARIA, focus state, hộp thoại điều khiển bằng bàn phím và hỗ trợ `prefers-reduced-motion`.

---

## Lưu tiến trình

Game tự lưu vào `localStorage` với khóa:

```text
clockmakers-heart-v1
```

Dữ liệu lưu gồm:

- số sao cao nhất của từng chamber;
- chamber đang mở khóa và tiến trình hoàn thành;
- trạng thái đã xem phần kết;
- tùy chọn tắt tiếng;
- mức chất lượng đồ họa.

Nút **Start over** xóa tiến trình sửa chữa sau khi người chơi xác nhận. Tùy chọn âm thanh và chất lượng được áp dụng lại ở lần mở sau.

---

## Debug trong trình duyệt

Game expose đối tượng `window.__game` để kiểm tra nhanh từ DevTools Console:

```js
// Xem trạng thái hiện tại và thống kê render
__game.state
__game.info()

// Xem dữ liệu level và bảng đang chơi
__game.LEVELS
__game.level
__game.board

// Tự giải chamber hiện tại, chờ 0,5 giây giữa mỗi bánh
await __game.autoSolve(0.5)

// Mở toàn bộ chamber với 3 sao
__game.unlockAll(3)

// Quay về bản đồ hoặc màn tiêu đề
__game.goMap()
__game.goTitle()
```

Một số API khác như `place()`, `reward()`, `finale()`, `setAperture()` và các tham chiếu đến camera, renderer, audio, UI cũng có sẵn để kiểm thử thủ công.

---

## Lưu ý khi phát triển

- `index.html` là file bundle tự chứa khoảng **1,3 MB**; thay đổi trực tiếp cần cẩn thận vì phần lớn JavaScript đã được minify.
- Giữ nguyên cấu trúc `<head>`, `<body>`, canvas `#gl`, lớp UI `#ui` và vùng báo lỗi `#fatal`.
- Không thêm CDN nếu muốn giữ đặc tính chạy offline và tự chứa hoàn toàn.
- Khi sửa input, kiểm tra cả chuột, cảm ứng, bàn phím và bố cục điện thoại ngang.
- Khi sửa shader hoặc hậu kỳ, kiểm tra cả ba mức chất lượng và trường hợp không hỗ trợ floating-point render target.
- Khi thay đổi luật bánh răng, chạy lại cả 7 chamber vì các level sau phụ thuộc đồng thời vào chiều quay, tỷ số truyền, tầng và phát hiện kẹt.
- Có thể kiểm tra nhanh file bằng một static server và theo dõi lỗi trong DevTools Console; game cũng ghi cảnh báo rõ khi WebGL 2 hoặc post-processing không khả dụng.
