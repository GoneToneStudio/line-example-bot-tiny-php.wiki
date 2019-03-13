我們要讓機器人回傳貼圖訊息，Json 格式如下：
```json
{
    "type": "sticker",
    "packageId": 1,
    "stickerId": 1
}
```

當機器人收到關鍵字訊息 `sticker` 或 `貼圖` 或 `貼紙`，則回傳貼圖，PHP 的寫法如下：
```php
if (strtolower($message['text']) == "sticker" || $message['text'] == "貼圖" || $message['text'] == "貼紙") {
    $client->replyMessage(array(
        'replyToken' => $event['replyToken'],
        'messages' => array(
            array(
                'type' => 'sticker', // 訊息類型 (貼圖)
                'packageId' => 1, // 貼圖包 ID
                'stickerId' => 1 // 貼圖 ID
            )
        )
    ));
}
```

- 在 `type` 那我們設定 `sticker`，代表訊息類型為貼圖。
- 在 `packageId` 那可以自行修改成您想讓機器人回復貼圖的貼圖包 ID。
***貼圖 ID 查詢：https://developers.line.biz/media/messaging-api/messages/sticker_list.pdf***
- 在 `stickerId` 那可以自行修改成您想讓機器人回復貼圖的貼圖 ID。
***貼圖 ID 查詢：https://developers.line.biz/media/messaging-api/messages/sticker_list.pdf***
- 判斷式中的 `$message['text']` 為使用者傳送的文字，您可自行修改判斷式。

### 範例圖
![](http://i.imgur.com/aVi1nfR.png)

官方文檔：https://developers.line.biz/en/reference/messaging-api#sticker-message