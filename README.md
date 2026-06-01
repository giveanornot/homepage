# giveanornot.com

個人 link-in-bio 頁面，雙身份版面。

## 結構

```
index.html
style.css
img/
  avatar-giveanornot.png   # 64x64 pixel art 頭貼
  avatar-ananq.png         # 64x64 頭貼
  btn88-blog-giveanornot.png  # 88x31 blog button
  btn88-blog-ananq.png        # 88x31 blog button
  icon-mastodon.png        # 24x24
  icon-instagram.png       # 24x24
  icon-telegram.png        # 24x24
  icon-threads.png         # 24x24
  icon-email.png           # 24x24
```

## 設計

- 兩個全寬 pane 垂直疊放，各佔 50dvh
- **giveanornot**：深酒紅背景 `#1a0e10`，深色卡片
- **ananq**：淺粉背景 `#fff0f3`，淺色卡片
- 兩個 pane 共用相同點點背景圖案（與 blog.giveanornot.com 一致）
- 字型：Silkscreen（pixel art 風格）
- 所有圓角移除，`box-shadow: 3px 3px 0` 像素偏移陰影

## 連結

| 身份 | 連結 |
|------|------|
| giveanornot blog | https://blog.giveanornot.com |
| giveanornot Mastodon | https://g0v.social/@giveanornot |
| giveanornot Instagram | https://instagram.com/giveanornot |
| giveanornot Telegram | https://t.me/giveanornot |
| ananq blog | https://blog.ananq.me |
| ananq Threads | https://www.threads.net/@ananq_0w0 |
| ananq Instagram | https://instagram.com/ananq_0w0 |
| ananq Mastodon | https://g0v.social/@ananq_0w0 |

## 待完成

- [ ] 放入所有 `img/` 圖片
- [ ] 製作 88x31 blog buttons（pixel art 風格）
- [ ] 部署到 giveanornot.com
