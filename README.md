# boshiamy_ime_embed.html
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>嵌入式線上嘸蝦米輸入法 (Boshiamy IME Embed)</title>
    <!-- 重要的 CSS：移除邊距，讓 iframe 佔滿整個視窗 -->
    <style>
        /* 確保頁面本身沒有邊距和填充 */
        body, html {
            margin: 0;
            padding: 0;
            width: 100%;
            height: 100%;
            overflow: hidden; /* 防止滾動條出現 */
            font-family: 'Inter', sans-serif;
        }

        /* 讓 iframe 填滿整個視窗 */
        #boshiamy-iframe {
            border: none;
            width: 100%;
            height: 100%;
        }

        /* Notion 嵌入後的樣式優化 */
        @media (max-width: 768px) {
             #boshiamy-iframe {
                /* 在手機上可能需要微調高度，但 100% 應該適用於 Notion 嵌入 */
            }
        }
    </style>
    <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-gray-50">
    <!-- 嵌入目標網頁的 iframe -->
    <!-- 即使目标網站有限制，此方法仍是嵌入外部內容最標準的作法 -->
    <iframe
        id="boshiamy-iframe"
        src="https://boshiamy.then.tw/ime"
        title="線上嘸蝦米輸入法"
        allow="keyboard-input"
    >
        <!-- 如果瀏覽器不支援 iframe 則顯示此訊息 -->
        <p>您的瀏覽器不支援 iframe。請直接訪問 <a href="https://boshiamy.then.tw/ime">線上嘸蝦米輸入法</a>。</p>
    </iframe>
</body>
</html>
