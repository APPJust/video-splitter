# 影片切割工具 by Paul

線上使用：https://appjust.github.io/video-splitter/

把一支長影片依固定長度（預設 900 秒）切成多段 MP4，效果等同：

```
ffmpeg -i input.mp4 -c:v libx264 -c:a aac -map 0 -segment_time 900 -f segment -reset_timestamps 1 output_%03d.mp4
```

- 全部在你自己的瀏覽器裡處理，影片不會上傳到任何地方
- 不需要安裝 ffmpeg，不會被 Windows「智慧型應用程式控制」封鎖
- 需要電腦版 Chrome 或 Edge（Firefox、Safari、手機不支援）

## 使用方式

1. 選擇影片（或拖曳到頁面上）
2. 輸出資料夾可以不選：沒選的話，會在影片所在的資料夾裡建立「影片名_切割」資料夾
3. 設定每段長度（秒）和模式
   - 標準：重新編碼 H.264＋AAC，切點準確
   - 快速：不重新編碼，切點對齊關鍵影格，速度快很多
4. 按「開始切割」，瀏覽器詢問能否編輯檔案時按「允許」

`index.html` 是單一檔案，下載後直接用 Chrome／Edge 開啟也能離線使用。

## 授權

切割引擎使用 [Mediabunny](https://mediabunny.dev) 1.66.7，未經修改內嵌於 `index.html`，以 MPL-2.0 授權（見 `MEDIABUNNY-LICENSE.txt`，原始碼：https://github.com/Vanilagy/mediabunny）。
