# AI Hair

Repo của app AI Hair - AI Hairstyle Try On. Hiện có design token: các biến thiết kế của app (Android, khung 360 × 800), lấy từ trang [Foundation trong Figma](https://www.figma.com/design/oVqjkNabw81rI0kPz8J4LS/AI-HAIR-A004?node-id=3-31). Lấy ngày 19/12/2026.

| Tệp | Dùng để |
|---|---|
| `design-tokens/tokens.json` | Nguồn gốc, giữ nguyên tên biến trong Figma. Sửa ở đây. |
| `design-tokens/tokens.css` | Biến CSS, tự sinh từ `tokens.json`. Không sửa tay. |
| `design-tokens/build.mjs` | Sinh lại `tokens.css` và báo lỗi nếu token trỏ sai. |

## Chọn token nào

Màu chia 2 cấp, cấp sau trỏ về cấp trước:

```
palette          semantic
brand/600    →   surface/brand/primary
#ff5d2c          nền màu thương hiệu
```

1. Trên màn hình, dùng token **semantic** theo vai trò: surface là nền, text & icon là chữ và icon, stroke là viền, state là trạng thái.
2. Không dùng thẳng **palette**. Palette chỉ để semantic trỏ vào.
3. Tệp Figma chưa có token component, nên nút, thẻ, chip... cũng dùng semantic.

Khoảng cách dùng `gap & margin`, bo góc dùng `corner radius`, không dùng `root`. Chữ dùng cả kiểu chữ (ví dụ `body/14px/regular`), không ghép lẻ cỡ chữ với chiều cao dòng.

```css
@import './design-tokens/tokens.css';

.cta {
  background: var(--ah-surface-brand-primary);
  color: var(--ah-text-icon-primary-inverse);
  padding: var(--ah-gap-margin-16);
  border-radius: var(--ah-corner-radius-full);
}
```

Dark mode: thêm `data-theme="dark"` vào thẻ `<html>`, các biến semantic tự đổi sang giá trị tối. `tokens.css` không kèm font, dự án cần tự nạp Hanken Grotesk.

## Cập nhật khi Figma đổi

1. Sửa giá trị trong `tokens.json`.
2. Chạy `node design-tokens/build.mjs` (không cần cài gói nào).
3. Sửa bảng dưới đây nếu thêm, xoá hoặc đổi giá trị token, rồi commit cả ba tệp.

Cách viết trong `tokens.json`: `{palette.brand.600}` là trỏ tới token khác. Màu có `$extensions.mix` là màu gốc nhân độ mờ, `$value` là kết quả đã tính. Giá trị Dark nằm ở `$extensions.modes.dark`.

## Semantic (37)

Mỗi token có hai giá trị: Light (mặc định) và Dark (dùng khi `<html data-theme="dark">`). Cột "Có trên màn" đánh dấu token đã gắn vào ít nhất một lớp ngoài trang Foundation. Ô trống nghĩa là đã khai báo nhưng chưa thấy gắn.

| Token Figma | Biến CSS | Light | Dark | Có trên màn |
|---|---|---|---|---|
| surface/neutral/primary | `--ah-surface-neutral-primary` | `neutral/100` `#ffffff` | `neutral/1000` `#1a1f2b` | ✓ |
| surface/neutral/secondary | `--ah-surface-neutral-secondary` | `neutral/200` `#f6f8fa` | `neutral/1000` `#1a1f2b` | ✓ |
| surface/neutral/tertiary | `--ah-surface-neutral-tertiary` | `neutral/300` `#edf0f4` | `neutral/800` `#566074` | ✓ |
| surface/neutral/overlay-primary | `--ah-surface-neutral-overlay-primary` | `neutral/200` × 60% `#f6f8fa99` | `neutral/800` × 25% `#56607440` | ✓ |
| surface/neutral/overlay-second | `--ah-surface-neutral-overlay-second` | `neutral/400` × 25% `#e1e5eb40` | `neutral/700` × 25% `#7c849640` | ✓ |
| surface/neutral/inverse | `--ah-surface-neutral-inverse` | `neutral/1000` `#1a1f2b` | `neutral/100` `#ffffff` | ✓ |
| surface/brand/primary | `--ah-surface-brand-primary` | `brand/600` `#ff5d2c` | `brand/600` `#ff5d2c` | ✓ |
| surface/brand/hover | `--ah-surface-brand-hover` | `brand/500` `#ff7a50` | `brand/500` `#ff7a50` | ✓ |
| surface/brand/pressed | `--ah-surface-brand-pressed` | `brand/700` `#e04518` | `brand/700` `#e04518` | ✓ |
| surface/brand/subtle | `--ah-surface-brand-subtle` | `brand/100` `#fff1ec` | `brand/900` `#80280e` | ✓ |
| surface/brand/blush | `--ah-surface-brand-blush` | `blush/200` `#ffeadf` | `blush/900` `#613322` | ✓ |
| surface/brand/blush-subtle | `--ah-surface-brand-blush-subtle` | `blush/100` `#fff7f3` | `blush/1000` `#3d1f14` |  |
| surface/brand/active | `--ah-surface-brand-active` | `violet/600` `#8b5cf6` | `brand/700` `#e04518` | ✓ |
| surface/state/success-subtle | `--ah-surface-state-success-subtle` | `success/200` × 30% `#d1fadf4d` | `success/900` `#05603a` |  |
| surface/state/warning-subtle | `--ah-surface-state-warning-subtle` | `warning/100` `#fbf3e6` | `warning/900` `#614009` |  |
| surface/state/danger-subtle | `--ah-surface-state-danger-subtle` | `danger/200` × 30% `#f7d1ce4d` | `danger/800` × 30% `#861f194d` | ✓ |
| surface/state/info-subtle | `--ah-surface-state-info-subtle` | `info/100` `#eaf2fc` | `info/900` `#193a67` | ✓ |
| text & icon/primary/primary | `--ah-text-icon-primary-primary` | `neutral/1000` `#1a1f2b` | `neutral/100` `#ffffff` | ✓ |
| text & icon/primary/secondary | `--ah-text-icon-primary-secondary` | `neutral/800` `#566074` | `neutral/500` `#d0d5dd` | ✓ |
| text & icon/primary/tertiary | `--ah-text-icon-primary-tertiary` | `neutral/700` `#7c8496` | `neutral/600` `#a3aab8` | ✓ |
| text & icon/primary/disabled | `--ah-text-icon-primary-disabled` | `neutral/600` `#a3aab8` | `neutral/700` `#7c8496` | ✓ |
| text & icon/primary/inverse | `--ah-text-icon-primary-inverse` | `neutral/100` `#ffffff` | `neutral/1000` `#1a1f2b` | ✓ |
| text & icon/primary/brand | `--ah-text-icon-primary-brand` | `brand/600` `#ff5d2c` | `brand/500` `#ff7a50` | ✓ |
| text & icon/primary/link | `--ah-text-icon-primary-link` | `violet/500` `#a78bfa` | `violet/300` `#ddd6fe` | ✓ |
| text & icon/state/success | `--ah-text-icon-state-success` | `success/600` `#12b76a` | `success/400` `#6ce9a6` | ✓ |
| text & icon/state/warning | `--ah-text-icon-state-warning` | `warning/500` `#e09f2e` | `warning/400` `#e8b966` |  |
| text & icon/state/danger | `--ah-text-icon-state-danger` | `danger/600` `#f12717` | `danger/400` `#e88179` | ✓ |
| text & icon/state/info | `--ah-text-icon-state-info` | `info/600` `#2e7de0` | `info/400` `#82b1ec` |  |
| stroke/brand/primary | `--ah-stroke-brand-primary` | `neutral/100` `#ffffff` | `neutral/800` × 30% `#5660744d` | ✓ |
| stroke/brand/second | `--ah-stroke-brand-second` | `neutral/300` `#edf0f4` | `neutral/800` `#566074` | ✓ |
| stroke/brand/strong | `--ah-stroke-brand-strong` | `neutral/400` `#e1e5eb` | `neutral/700` `#7c8496` | ✓ |
| stroke/brand/brand | `--ah-stroke-brand-brand` | `brand/600` `#ff5d2c` | `brand/600` `#ff5d2c` | ✓ |
| stroke/brand/focus | `--ah-stroke-brand-focus` | `brand/400` `#ff9370` | `brand/400` `#ff9370` | ✓ |
| stroke/state/success | `--ah-stroke-state-success` | `success/600` `#12b76a` | `success/400` `#6ce9a6` | ✓ |
| stroke/state/warning | `--ah-stroke-state-warning` | `warning/600` `#d98a00` | `warning/400` `#e8b966` |  |
| stroke/state/danger | `--ah-stroke-state-danger` | `danger/600` `#f12717` | `danger/400` `#e88179` |  |
| stroke/state/info | `--ah-stroke-state-info` | `info/600` `#2e7de0` | `info/400` `#82b1ec` |  |

## Palette (80)

Không dùng thẳng trên màn hình, chỉ để token semantic trỏ vào. Biến CSS dạng `--ah-brand-600`.

| Dải | 100 | 200 | 300 | 400 | 500 | 600 | 700 | 800 | 900 | 1000 |
|---|---|---|---|---|---|---|---|---|---|---|
| brand | `#fff1ec` | `#ffdace` | `#ffb8a1` | `#ff9370` | `#ff7a50` | `#ff5d2c` | `#e04518` | `#b33712` | `#80280e` | `#4d180a` |
| blush | `#fff7f3` | `#ffeadf` | `#ffd9c7` | `#ffc2a8` | `#f9a988` | `#e88a66` | `#c06845` | `#8f4b30` | `#613322` | `#3d1f14` |
| neutral | `#ffffff` | `#f6f8fa` | `#edf0f4` | `#e1e5eb` | `#d0d5dd` | `#a3aab8` | `#7c8496` | `#566074` | `#343c4e` | `#1a1f2b` |
| success | `#ecfdf3` | `#d1fadf` | `#a6f4c5` | `#6ce9a6` | `#32d583` | `#12b76a` | `#039855` | `#027a48` | `#05603a` | `#054f31` |
| warning | `#fbf3e6` | `#f7e5c7` | `#f0d099` | `#e8b966` | `#e09f2e` | `#d98a00` | `#b07003` | `#865706` | `#614009` | `#3e2a0b` |
| danger | `#fbeae9` | `#f7d1ce` | `#f0aba6` | `#e88179` | `#f1493b` | `#f12717` | `#b0261d` | `#861f19` | `#611916` | `#3e1313` |
| info | `#eaf2fc` | `#d1e2f8` | `#abcbf3` | `#82b1ec` | `#5494e6` | `#2e7de0` | `#2766b6` | `#204f8d` | `#193a67` | `#132743` |
| violet | `#f5f3ff` | `#ede9fe` | `#ddd6fe` | `#c4b5fd` | `#a78bfa` | `#8b5cf6` | `#7c3aed` | `#6d28d9` | `#5b21b6` | `#4c1d95` |

## Kích thước (93)

| Nhóm | Token | Giá trị |
|---|---|---|
| root | `0`, `1`, `2`, `3`, `4`, `6`, `8`, `10`, `12`, `14`, `16`, `18`, `20`, `24`, `26`, `28`, `32`, `36`, `40`, `44`, `48`, `56`, `62`, `64`, `66`, `72`, `80`, `88`, `96` | 0px, 1px, 2px, 3px, 4px, 6px, 8px, 10px, 12px, 14px, 16px, 18px, 20px, 24px, 26px, 28px, 32px, 36px, 40px, 44px, 48px, 56px, 62px, 64px, 66px, 72px, 80px, 88px, 96px |
| corner radius | `4`, `6`, `8`, `12`, `16`, `20`, `24`, `full` | 4px, 6px, 8px, 12px, 16px, 20px, 24px, 96px |
| border | `1`, `2` | 1px, 2px |
| gap & margin | `4`, `8`, `12`, `16`, `20`, `24`, `32`, `40`, `48`, `64` | 4px, 8px, 12px, 16px, 20px, 24px, 32px, 40px, 48px, 64px |
| opacity | `3%`, `8%`, `16%`, `24%`, `32%`, `40%`, `48%`, `56%`, `64%`, `72%` | 0.03, 0.08, 0.16, 0.24, 0.32, 0.4, 0.48, 0.56, 0.64, 0.72 |
| layout/android | `width`, `height`, `columns`, `margin`, `gutter`, `status-bar`, `app-bar`, `bottom-navigation`, `system-navigation`, `touch-target`, `icon` | 360px, 800px, 4, 16px, 12px, 24px, 48px, 64px, 48px, 48px, 24px |
| layout/ios | `width`, `height`, `columns`, `margin`, `gutter`, `status-bar`, `app-bar`, `bottom-navigation`, `system-navigation` | 390px, 844px, 4, 16px, 12px, 54px, 44px, 62px, 21px |
| layout/ipados | `width`, `height`, `columns`, `margin`, `gutter`, `status-bar`, `app-bar`, `bottom-navigation`, `system-navigation` | 834px, 1194px, 8, 20px, 16px, 24px, 44px, 62px, 21px |
| grid container | `8`, `12`, `16`, `20`, `24` | 8px, 12px, 16px, 20px, 24px |

## Kiểu chữ (26 kiểu, 36 biến)

Font Hanken Grotesk. Dùng class theo kiểu chữ, ví dụ `.ah-body-14-regular`.

| Style Figma | Class CSS | Cỡ / dòng | Đậm | Có trên màn |
|---|---|---|---|---|
| heading/h1/bold.ag | `.ah-heading-h1-bold` | 64px / 72px | 700 |  |
| heading/h2/bold.ag | `.ah-heading-h2-bold` | 56px / 64px | 700 |  |
| heading/h3/bold.ag | `.ah-heading-h3-bold` | 48px / 56px | 700 |  |
| heading/h4/bold.ag | `.ah-heading-h4-bold` | 32px / 40px | 700 | ✓ |
| heading/h5/bold.ag | `.ah-heading-h5-bold` | 18px / 26px | 700 | ✓ |
| body/24px/regular.ag | `.ah-body-24-regular` | 24px / 32px | 400 |  |
| body/24px/medium.ag | `.ah-body-24-medium` | 24px / 32px | 500 | ✓ |
| body/24px/bold.ag | `.ah-body-24-bold` | 24px / 32px | 700 | ✓ |
| body/18px/regular.ag | `.ah-body-18-regular` | 18px / 26px | 400 |  |
| body/18px/medium.ag | `.ah-body-18-medium` | 18px / 26px | 500 |  |
| body/18px/bold.ag | `.ah-body-18-bold` | 18px / 26px | 700 | ✓ |
| body/14px/regular.ag | `.ah-body-14-regular` | 14px / 20px | 400 | ✓ |
| body/14px/medium.ag | `.ah-body-14-medium` | 14px / 20px | 500 | ✓ |
| body/14px/bold.ag | `.ah-body-14-bold` | 14px / 20px | 700 | ✓ |
| body/12px/regular.ag | `.ah-body-12-regular` | 12px / 18px | 400 | ✓ |
| body/12px/medium.ag | `.ah-body-12-medium` | 12px / 18px | 500 | ✓ |
| body/12px/bold.ag | `.ah-body-12-bold` | 12px / 18px | 700 | ✓ |
| body/10px/regular.ag | `.ah-body-10-regular` | 10px / 16px | 400 | ✓ |
| body/10px/medium.ag | `.ah-body-10-medium` | 10px / 16px | 500 |  |
| body/10px/bold.ag | `.ah-body-10-bold` | 10px / 16px | 700 |  |
| body/16px/regular.ag | `.ah-body-16-regular` | 16px / 24px | 400 | ✓ |
| body/16px/medium.ag | `.ah-body-16-medium` | 16px / 24px | 500 | ✓ |
| body/16px/bold.ag | `.ah-body-16-bold` | 16px / 24px | 700 | ✓ |
| Token/button/16px.bold.Ag | `.ah-token-button-16px-bold` | 16px / 24px | 700 | ✓ |
| Token/button/14px.bold.Ag | `.ah-token-button-14px-bold` | 14px / 24px | 700 | ✓ |
| Token/button/12px.bold.Ag | `.ah-token-button-12px-bold` | 12px / 24px | 700 | ✓ |

## Hiệu ứng (7)

| Style Figma | Class CSS | Gồm | Có trên màn |
|---|---|---|---|
| shadow/elevation-2 | `.ah-effect-shadow-elevation-2` | bóng 0px 0px blur 12px `#3838381a` | ✓ |
| intershadonw/card-press | `.ah-effect-intershadonw-card-press` | bóng trong 5px 5px blur 40.8px `#e5b09540` | ✓ |
| backgroundblur/lg | `.ah-effect-backgroundblur-lg` | blur nền 60px | ✓ |
| intershadonw/card-default | `.ah-effect-intershadonw-card-default` | bóng 0px 4px blur 4px `#ffb5b540`, bóng trong 0px 4px blur 11.6px `#ffffffab` |  |
| shadow/elevation-1 | `.ah-effect-shadow-elevation-1` | bóng 0px 0px blur 11.3px `#b5837421` | ✓ |
| dropdw/hover-focus/md.blue | `.ah-effect-dropdw-hover-focus-md-blue` | bóng 0px 0px blur 0px spread 3px `#e6f7ff` |  |
| shadow/elevation-3 | `.ah-effect-shadow-elevation-3` | bóng 11px 0px blur 8px `#9775e814`, bóng -4px 0px blur 11.3px `#f6ba8f21` | ✓ |

## Điểm cần lưu ý trong tệp Figma

- **Tên giữ đúng như Figma, kể cả chỗ sai chính tả**, để tra hai bên khớp nhau: `intershadonw/*` (inner shadow), `dropdw/*` (dropdown).
- **`stroke/brand/primary`, `second`, `strong` thực ra là màu xám** (`neutral/*`). Chỉ `stroke/brand/brand` và `focus` là màu cam.
- **`surface/brand/active` lệch tông giữa hai mode:** Light trỏ `violet/600` (tím), Dark trỏ `brand/700` (cam).
- **Dark mode:** `surface/neutral/primary` và `secondary` cùng trỏ `neutral/1000`, nên hai lớp nền trùng màu.
- **Tên `line-height/*` không khớp giá trị:** ví dụ `line-height/8px` là 14px, `line-height/16px` là 24px. Tên có vẻ chỉ cỡ chữ đi kèm. Kiểu chữ đã ghép sẵn đúng giá trị, nên ưu tiên dùng class kiểu chữ.
- **Độ mờ trong màu ghép (25%, 30%, 60%) không có trong nhóm `opacity`**, nên ghi thẳng số.
- **`intershadonw/card-default` có một bóng ngoài**, không chỉ bóng trong như tên gọi.
- **Nhóm `layout` có cả iOS và iPadOS**, dù app này chỉ làm Android.
- Trang Typography dùng câu mẫu của một app khác ("Hạn mức 500K", "Vay nhanh 24h"). Câu mẫu không ảnh hưởng token, nhưng nên thay.
- Các style gradient (`gradient/primary`, `gradient/blush-header`...) và style bàn phím G-Board chưa đưa vào đây.
