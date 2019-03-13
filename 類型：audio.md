我們要讓機器人回傳音頻訊息，Json 格式如下：
```json
{
    "type": "audio",
    "originalContentUrl": "https://api.reh.tw/line/bot/example/assets/audios/example.ogg",
    "duration": 3000
}
```

當機器人收到關鍵字訊息 `audio` 或 `音頻` 或 `音樂`，則回傳音頻，PHP 的寫法如下：
```php
if (strtolower($message['text']) == "audio" || $message['text'] == "音頻" || $message['text'] == "音樂") {
    $audiofile = dirname(dirname(__FILE__)).'/assets/audios/example.ogg'; // 音樂文件路徑
    $audiofileurl = 'https://api.reh.tw/line/bot/example/assets/audios/example.ogg'; // 音樂文件網址
    
    // 使用 getID3 取得音樂長度 (毫秒)
    require_once(dirname(dirname(__FILE__)).'/assets/getid3/getid3.php');
    $getID3 = new getID3;
    $file = $getID3->analyze($audiofile);
    $milliseconds = round($file['playtime_seconds'] * 1000); // 音樂長度 (毫秒)
    
    $client->replyMessage(array(
        'replyToken' => $event['replyToken'],
        'messages' => array(
            array(
                'type' => 'audio', // 訊息類型 (音樂)
                'originalContentUrl' => $audiofileurl, // 回復音樂
                'duration' => $milliseconds // 音樂長度 (毫秒)
            )
        )
    ));
}
```

- 在 `type` 那我們設定 `audio`，代表訊息類型為音頻。
- 在 `originalContentUrl` 那可以自行修改成您想讓機器人回復的音頻網址。
***PS：必須是 https 加密、網址最大 1000 個字符、音頻長度小於 1 分鐘、影片大小最大 10 MB***
- 在 `duration` 那設定為音頻長度 (毫秒)，單位計算 1 秒 \* 1000。
***PS：我們使用了 getID3 自動取得音樂長度，詳情請看專案***
- 判斷式中的 `$message['text']` 為使用者傳送的文字，您可自行修改判斷式。

### 範例圖
![](http://i.imgur.com/3ILLWrJ.png)

官方文檔：https://developers.line.biz/en/reference/messaging-api#audio-message