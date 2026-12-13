# 🎛️ PID 控制倒單擺 PID Control

Cart-pole 倒單擺 PID 調校遊戲，單一 `index.html`、零依賴、繁體中文、手機優先。

## 功能
- RK4 積分 cart-pole 動力學（小車 1 kg、擺錘 0.1 kg、擺長 0.5 m、軌道 ±2.4 m）
- Kp／Ki／Kd 滑桿即時調校，積分 anti-windup、推力限幅 ±30 N、少量位置回正項
- 預設：穩定／震盪／不穩定；左右擾動推力按鈕
- 自動 PID／手動模式（按住按鈕或方向鍵）
- 角度與位置歷史圖表、存活時間計分與本機最佳紀錄
- `window.__app` 測試介面（derivatives/pidForce/simulate/applyPreset/push 等）

## 免責聲明
簡化控制理論教學模擬，增益數值不適用於真實設備。
