我們要讓機器人回傳文字訊息，Json 格式如下：
```json
{
    "type": "text",
    "text": "Hello, world!"
}
```

當機器人收到關鍵字訊息 `text` 或 `文字`，則回傳 Hello, world!，PHP 的寫法如下：
```php
if (strtolower($message['text']) == "text" || $message['text'] == "文字") {
    $client->replyMessage(array(
        'replyToken' => $event['replyToken'],
        'messages' => array(
            array(
                'type' => 'text', // 訊息類型 (文字)
                'text' => 'Hello, world!' // 回復訊息
            )
        )
    ));
}
```

- 在 `type` 那我們設定 `text`，代表訊息類型為文字。
- 在 `text` 那可以自行修改成您想讓機器人回復的訊息。
***PS：文字最大 2000 個字符***
- 判斷式中的 `$message['text']` 為使用者傳送的文字，您可自行修改判斷式。

### 範例圖
![](http://i.imgur.com/6MMPcZS.png)

官方文檔：https://developers.line.biz/en/reference/messaging-api#text-message