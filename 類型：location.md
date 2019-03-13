我們要讓機器人回傳位置訊息，Json 格式如下：
```json
{
    "type": "location",
    "title": "Example location",
    "address": "台灣高雄市三民區大昌一路 98 號 (立志中學)",
    "latitude": 22.653742,
    "longitude": 120.32652400000006
}
```

當機器人收到關鍵字訊息 `location` 或 `地址` 或 `位置`，則回傳位置，PHP 的寫法如下：
```php
if (strtolower($message['text']) == "location" || $message['text'] == "地址" || $message['text'] == "位置") {
    $client->replyMessage(array(
        'replyToken' => $event['replyToken'],
        'messages' => array(
            array(
                'type' => 'location', // 訊息類型 (位置)
                'title' => 'Example location', // 回復標題
                'address' => '台灣高雄市三民區大昌一路 98 號 (立志中學)', // 回復地址
                'latitude' => 22.653742, // 地址緯度
                'longitude' => 120.32652400000006 // 地址經度
            )
        )
    ));
}
```

- 在 `type` 那我們設定 `location`，代表訊息類型為位置。
- 在 `title` 那可以自行修改成您想讓機器人回復位置時顯示的標題。
***PS：文字最大 100 個字符***
- 在 `address` 那可以自行修改成您想讓機器人回復位置時顯示的位置名稱。
***PS：文字最大 100 個字符***
- 在 `latitude` 那可以自行修改成您想讓機器人回復位置的緯度。
***PS：網路上有工具可將地址轉換成經緯度***
- 在 `longitude` 那可以自行修改成您想讓機器人回復位置的經度。
***PS：網路上有工具可將地址轉換成經緯度***
- 判斷式中的 `$message['text']` 為使用者傳送的文字，您可自行修改判斷式。

### 範例圖
![](http://i.imgur.com/o8CXhpG.png)

官方文檔：https://developers.line.biz/en/reference/messaging-api#location-message