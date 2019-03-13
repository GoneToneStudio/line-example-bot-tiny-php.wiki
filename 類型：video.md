我們要讓機器人回傳影片訊息，Json 格式如下：
```json
{
    "type": "video",
    "originalContentUrl": "https://api.reh.tw/line/bot/example/assets/videos/example.mp4",
    "previewImageUrl": "https://api.reh.tw/line/bot/example/assets/images/example.jpg"
}
```

當機器人收到關鍵字訊息 `video` 或 `視頻` 或 `影片`，則回傳影片，PHP 的寫法如下：
```php
if (strtolower($message['text']) == "video" || $message['text'] == "視頻" || $message['text'] == "影片") {
    $client->replyMessage(array(
        'replyToken' => $event['replyToken'],
        'messages' => array(
            array(
                'type' => 'video', // 訊息類型 (影片)
                'originalContentUrl' => 'https://api.reh.tw/line/bot/example/assets/videos/example.mp4', // 回復影片
                'previewImageUrl' => 'https://api.reh.tw/line/bot/example/assets/images/example.jpg' // 回復的預覽圖片
            )
        )
    ));
}
```

- 在 `type` 那我們設定 `video`，代表訊息類型為影片。
- 在 `originalContentUrl` 那可以自行修改成您想讓機器人回復的影片網址。
***PS：必須是 https 加密、網址最大 1000 個字符、影片長度小於 1 分鐘、影片大小最大 10 MB***
- 在 `previewImageUrl` 那可以自行修改成您想讓機器人回復的預覽圖片網址。
***PS：必須是 https 加密、網址最大 1000 個字符、圖片長寬最大 240 x 240、圖片大小最大 1 MB***
- 判斷式中的 `$message['text']` 為使用者傳送的文字，您可自行修改判斷式。

### 範例圖
![](http://i.imgur.com/24fDSes.png)

官方文檔：https://developers.line.biz/en/reference/messaging-api#video-message