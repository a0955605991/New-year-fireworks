# 巷口跨年煙火 2026 → 2027

站在台灣老巷子裡往上看的跨年煙火。純 HTML + Canvas + JavaScript，一個檔案，不用安裝任何東西。

- 平常：點夜空就能自己放煙火（尺玉、千輪、冠菊、低空、百發、連發）
- 跨年：依照觀看者裝置的時間，12/31 23:58:54 自動開演，2027 在零點整炸開
- 想先看：按「預演跨年」，全長約 2 分鐘，煙火跟著音樂的拍子放
- 手機直放、橫放都可以看

> 瀏覽器規定要先點一下畫面才能播放聲音。

## 放上 GitHub Pages

1. 在 GitHub 建一個新的 repository（要設成 Public）
2. 按 **uploading an existing file**，把這個資料夾**裡面**的 8 個檔案全部選起來上傳（手機也可以），再按 **Commit changes**
3. 到 **Settings → Pages**，Source 選 **Deploy from a branch**，Branch 選 **main**、資料夾選 **/ (root)**，按 **Save**
4. 等一兩分鐘，網址會是 `https://你的帳號.github.io/repository名稱/`

直接在電腦上點兩下 `index.html` 也能看煙火，但瀏覽器會擋住聲音檔，要放上網站才有聲音。

## 素材與授權

請保留這一段，也不要拿掉網頁最下面的音樂標示。

### 音樂

**PV_Emotional** by **PeriTune**
- 來源：https://peritune.com/blog/2018/12/27/pv_emotional/
- 授權：[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/by/4.0/)
- 檔案 `pv.mp3` 只改了檔名，內容沒有修改。播放時由網頁調整音量，中途打開會從當下的秒數開始播

Music: "PV_Emotional" by PeriTune (https://peritune.com/), licensed under CC BY 4.0. File renamed; audio unmodified.

### 煙火音效

`boom1–3.mp3`、`lift.mp3` 由下列真實錄音剪輯、調整音色而成，都是 [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)，不需要標示，寫在這裡表示感謝：

- [kingsrow](https://freesound.org/s/349797/)、[schafferdavid](https://freesound.org/s/198337/)、[sloppyjoe24](https://freesound.org/s/325663/)（Freesound，經由 FSD50K 與 [game-sound-effects](https://github.com/ChrisWu132/game-sfx)）

### 年份數字的字體

**Shippori Mincho B1**，Copyright 2021 The Shippori Mincho Project Authors (https://github.com/fontdasu/ShipporiMincho)，授權為 SIL Open Font License 1.1，全文在 `ShipporiMincho-OFL.txt`。網頁裡只內嵌了數字的部分。
