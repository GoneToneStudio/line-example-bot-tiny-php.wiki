我們要讓機器人回傳圖片地圖訊息，Json 格式如下：
```json
{
    "type": "imagemap",
    "baseUrl": "https://api.reh.tw/line/bot/example/assets/images/example",
    "altText": "Example imagemap"
    "baseSize": {
        "height": 1040,
        "width": 1040
    },
    "actions": [
        {
            "type": "uri",
            "linkUri": "https://github.com/GoneTone/line-example-bot-php",
            "area": {
                "x": 0,
                "y": 0,
                "width": 520,
                "height": 1040
            }
        },
        {
            "type": "message",
            "text": "Hello",
            "area": {
                "x": 520,
                "y": 0,
                "width": 520,
                "height": 1040
            }
        }
    ]
}
```

當機器人收到關鍵字訊息 `imagemap` 或 `圖像地圖` 或 `圖片地圖`，則回傳圖片地圖，PHP 的寫法如下：
```php
if (strtolower($message['text']) == "imagemap" || $message['text'] == "圖像地圖" || $message['text'] == "圖片地圖") {
    $client->replyMessage(array(
        'replyToken' => $event['replyToken'],
        'messages' => array(
            array(
                'type' => 'imagemap', // 訊息類型 (圖片地圖)
                'baseUrl' => 'https://api.reh.tw/line/bot/example/assets/images/example', // 圖片網址 (可調整大小 240px, 300px, 460px, 700px, 1040px)
                'altText' => 'Example imagemap', // 替代文字
                'baseSize' => array(
                    'height' => 1040, // 圖片寬
                    'width' => 1040 // 圖片高
                ),
                'actions' => array(
                    array(
                        'type' => 'uri', // 類型 (網址)
                        'linkUri' => 'https://github.com/GoneTone/line-example-bot-php', // 連結網址
                        'area' => array(
                            'x' => 0, // 點擊位置 X 軸
                            'y' => 0, // 點擊位置 Y 軸
                            'width' => 520, // 點擊範圍寬度
                            'height' => 1040 // 點擊範圍高度
                        )
                    ),
                    array(
                        'type' => 'message', // 類型 (用戶發送訊息)
                        'text' => 'Hello', // 發送訊息
                        'area' => array(
                            'x' => 520, // 點擊位置 X 軸
                            'y' => 0, // 點擊位置 Y 軸
                            'width' => 520, // 點擊範圍寬度
                            'height' => 1040 // 點擊範圍高度
                        )
                    )
                )
            )
        )
    ));
}
```

- 在 `type` 那我們設定 `imagemap`，代表訊息類型為圖片地圖。
- 在 `baseUrl` 那可以自行修改成您想讓機器人回復的圖片。
***PS：圖片網址結尾必須包含圖片的像素，例如 https://api.reh.tw/line/bot/example/assets/images/example/1040 (詳情請看專案)、網址最大 1000 個字符***
- 在 `altText` 那可以自行修改成您想讓機器人回復圖片地圖的替代文字。
***文字最大 400 個字元***
- 在 `baseSize.width` 那設定為 1040 像素。
- 在 `baseSize.height` 那設定為 1040 像素。
- 在 `actions.type` 那可以使用的功能為 `uri` 、 `message`。
- 判斷式中的 `$message['text']` 為使用者傳送的文字，您可自行修改判斷式。

### 範例圖
![](http://i.imgur.com/qT504Qx.png)

官方文檔：https://developers.line.biz/en/reference/messaging-api#imagemap-message