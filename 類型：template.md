#### 快速連結
- [類型：template (buttons)](#類型buttons)
- [類型：template (confirm)](#類型confirm)
- [類型：template (carousel)](#類型carousel)
- [類型：template (image_carousel)](#類型image_carousel)

### 類型：buttons
我們要讓機器人回傳按鈕模板訊息，Json 格式如下：
```json
{
    "type": "template",
    "altText": "Example buttons template",
    "template": {
        "type": "buttons",
        "thumbnailImageUrl": "https://api.reh.tw/line/bot/example/assets/images/example.jpg",
        "title": "Example Menu",
        "text": "Please select",
        "actions": [
            {
                "type": "postback",
                "label": "Postback example",
                "data": "action=buy&itemid=123"
            },
            {
                "type": "message",
                "label": "Message example",
                "text": "Message example"
            },
            {
                "type": "uri",
                "label": "Uri example",
                "uri": "https://github.com/GoneTone/line-example-bot-php"
            }
        ]
    }
}
```

當機器人收到關鍵字訊息 `buttons template` 或 `按鈕模板`，則回傳按鈕模板，PHP 的寫法如下：
```php
if (strtolower($message['text']) == "buttons template" || $message['text'] == "按鈕模板") {
    $client->replyMessage(array(
        'replyToken' => $event['replyToken'],
        'messages' => array(
            array(
                'type' => 'template', // 訊息類型 (模板)
                'altText' => 'Example buttons template', // 替代文字
                'template' => array(
                    'type' => 'buttons', // 類型 (按鈕)
                    'thumbnailImageUrl' => 'https://api.reh.tw/line/bot/example/assets/images/example.jpg', // 圖片網址 <不一定需要>
                    'title' => 'Example Menu', // 標題 <不一定需要>
                    'text' => 'Please select', // 文字
                    'actions' => array(
                        array(
                            'type' => 'postback', // 類型 (回傳)
                            'label' => 'Postback example', // 標籤 1
                            'data' => 'action=buy&itemid=123' // 資料
                        ),
                        array(
                            'type' => 'message', // 類型 (訊息)
                            'label' => 'Message example', // 標籤 2
                            'text' => 'Message example' // 用戶發送文字
                        ),
                        array(
                            'type' => 'uri', // 類型 (連結)
                            'label' => 'Uri example', // 標籤 3
                            'uri' => 'https://github.com/GoneTone/line-example-bot-php' // 連結網址
                        )
                    )
                )
            )
        )
    ));
}
```

- 在 `type` 那我們設定 `template`，代表訊息類型為模板。
- 在 `altText` 那可以自行修改成您想讓機器人回復按鈕模板的替代文字。
***文字最大 400 個字元***
- 在 `template.type` 那可以使用的樣式為 `buttons` 、 `confirm` 、 `carousel` 、 `image_carousel`，我們設定為 `buttons`，代表訊息類型為按鈕模板。
- 在 `template.thumbnailImageUrl` 那可以自行修改成您想讓機器人回復模板的封面圖片網址。
***PS：必須是 https 加密、網址最大 1000 個字符、圖片寬高比 1:1.51 、圖片最大寬度：1024 像素、圖片大小最大 1 MB，<不一定需要>***
- 在 `template.title` 那可以自行修改成您想讓機器人回復模板的標題。
***PS：文字最大 40 個字符，<不一定需要>***
- 在 `template.text` 那可以自行修改成您想讓機器人回復模板的文字。
***PS：文字最大 160 個字符 (無設定圖片或標題)、文字最大 60 個字符 (有設定圖片或標題)***
- 在 `template.actions.type` 那可以使用的功能為 `postback` 、 `message` 、 `uri`。
- 判斷式中的 `$message['text']` 為使用者傳送的文字，您可自行修改判斷式。

### 範例圖
![](http://i.imgur.com/T15GOZV.png)

### 類型：confirm
我們要讓機器人回傳確認模板訊息，Json 格式如下：
```json
{
    "type": "template",
    "altText": "Example confirm template",
    "template": {
        "type": "confirm",
        "text": "Are you sure?",
        "actions": [
            {
                "type": "message",
                "label": "Yes",
                "text": "Yes"
            },
            {
                "type": "message",
                "label": "No",
                "text": "No"
            }
        ]
    }
}
```

當機器人收到關鍵字訊息 `confirm template` 或 `確認模板`，則回傳確認模板，PHP 的寫法如下：
```php
if (strtolower($message['text']) == "confirm template" || $message['text'] == "確認模板") {
    $client->replyMessage(array(
        'replyToken' => $event['replyToken'],
        'messages' => array(
            array(
                'type' => 'template', // 訊息類型 (模板)
                'altText' => 'Example confirm template', // 替代文字
                'template' => array(
                    'type' => 'confirm', // 類型 (確認)
                    'text' => 'Are you sure?', // 文字
                    'actions' => array(
                        array(
                            'type' => 'message', // 類型 (訊息)
                            'label' => 'Yes', // 標籤 1
                            'text' => 'Yes' // 用戶發送文字 1
                        ),
                        array(
                            'type' => 'message', // 類型 (訊息)
                            'label' => 'No', // 標籤 2
                            'text' => 'No' // 用戶發送文字 2
                        )
                    )
                )
            )
        )
    ));
}
```

- 在 `type` 那我們設定 `template`，代表訊息類型為模板。
- 在 `altText` 那可以自行修改成您想讓機器人回復確認模板的替代文字。
***文字最大 400 個字元***
- 在 `template.type` 那可以使用的樣式為 `buttons` 、 `confirm` 、 `carousel` 、 `image_carousel`，我們設定為 `confirm`，代表訊息類型為確認模板。
- 在 `template.text` 那可以自行修改成您想讓機器人回復模板的文字。
***PS：文字最大 240 個字符 ***
- 在 `template.actions.type` 那可以使用的功能為 `postback` 、 `message` 、 `uri`。
- 判斷式中的 `$message['text']` 為使用者傳送的文字，您可自行修改判斷式。

### 範例圖
![](http://i.imgur.com/F8FWKlu.png)

### 類型：carousel
我們要讓機器人回傳輪播模板訊息，Json 格式如下：
```json
{
    "type": "template",
    "altText": "Example carousel template",
    "template": {
        "type": "carousel",
        "columns": [
            {
                "thumbnailImageUrl": "https://api.reh.tw/line/bot/example/assets/images/example.jpg",
                "title": "Example Menu 1",
                "text": "Description 1",
                "actions": [
                    {
                        "type": "postback",
                        "label": "Postback example 1",
                        "data": "action=buy&itemid=123"
                    },
                    {
                        "type": "message",
                        "label": "Message example 1",
                        "text": "Message example 1"
                    },
                    {
                        "type": "uri",
                        "label": "Uri example 1",
                        "uri": "https://github.com/GoneTone/line-example-bot-php"
                    }
                ]
            },
            {
                "thumbnailImageUrl": "https://api.reh.tw/line/bot/example/assets/images/example.jpg",
                "title": "Example Menu 2",
                "text": "Description 2",
                "actions": [
                    {
                        "type": "postback",
                        "label": "Postback example 2",
                        "data": "action=buy&itemid=123"
                    },
                    {
                        "type": "message",
                        "label": "Message example 2",
                        "text": "Message example 2"
                    },
                    {
                        "type": "uri",
                        "label": "Uri example 2",
                        "uri": "https://github.com/GoneTone/line-example-bot-php"
                    }
                ]
            }
        ]
    }
}
```

當機器人收到關鍵字訊息 `carousel template` 或 `旋轉木馬模板` 或 `輪播模板`，則回傳輪播模板，PHP 的寫法如下：
```php
if (strtolower($message['text']) == "carousel template" || $message['text'] == "旋轉木馬模板" || $message['text'] == "輪播模板") {
    $client->replyMessage(array(
        'replyToken' => $event['replyToken'],
        'messages' => array(
            array(
                'type' => 'template', // 訊息類型 (模板)
                'altText' => 'Example buttons template', // 替代文字
                'template' => array(
                    'type' => 'carousel', // 類型 (輪播)
                    'columns' => array(
                        array(
                            'thumbnailImageUrl' => 'https://api.reh.tw/line/bot/example/assets/images/example.jpg', // 圖片網址 <不一定需要>
                            'title' => 'Example Menu 1', // 標題 1 <不一定需要>
                            'text' => 'Description 1', // 文字 1
                            'actions' => array(
                                array(
                                    'type' => 'postback', // 類型 (回傳)
                                    'label' => 'postback example 1', // 標籤 1
                                    'data' => 'action=buy&itemid=123' // 資料
                                ),
                                array(
                                    'type' => 'message', // 類型 (訊息)
                                    'label' => 'Message example 1', // 標籤 2
                                    'text' => 'Message example 1' // 用戶發送文字
                                ),
                                array(
                                    'type' => 'uri', // 類型 (連結)
                                    'label' => 'Uri example 1', // 標籤 3
                                    'uri' => 'https://github.com/GoneTone/line-example-bot-php' // 連結網址
                                )
                            )
                        ),
                        array(
                            'thumbnailImageUrl' => 'https://api.reh.tw/line/bot/example/assets/images/example.jpg', // 圖片網址 <不一定需要>
                            'title' => 'Example Menu 2', // 標題 2 <不一定需要>
                            'text' => 'Description 2', // 文字 2
                            'actions' => array(
                                array(
                                    'type' => 'postback', // 類型 (回傳)
                                    'label' => 'postback example 2', // 標籤 1
                                    'data' => 'action=buy&itemid=123' // 資料
                                ),
                                array(
                                    'type' => 'message', // 類型 (訊息)
                                    'label' => 'Message example 2', // 標籤 2
                                    'text' => 'Message example 2' // 用戶發送文字
                                ),
                                array(
                                    'type' => 'uri', // 類型 (連結)
                                    'label' => 'Uri example 2', // 標籤 3
                                    'uri' => 'https://github.com/GoneTone/line-example-bot-php' // 連結網址
                                )
                            )
                        )
                    )
                )
            )
        )
    ));
}
```

- 在 `type` 那我們設定 `template`，代表訊息類型為模板。
- 在 `altText` 那可以自行修改成您想讓機器人回復輪播模板的替代文字。
***文字最大 400 個字元***
- 在 `template.type` 那可以使用的樣式為 `buttons` 、 `confirm` 、 `carousel` 、 `image_carousel`，我們設定為 `carousel`，代表訊息類型為輪播模板。
- 在 `template.columns.thumbnailImageUrl` 那可以自行修改成您想讓機器人回復模板的封面圖片網址。
***PS：必須是 https 加密、網址最大 1000 個字符、圖片寬高比 1:1.51 、圖片最大寬度：1024 像素、圖片大小最大 1 MB，<不一定需要>***
- 在 `template.columns.title` 那可以自行修改成您想讓機器人回復模板的標題。
***PS：文字最大 40 個字符，<不一定需要>***
- 在 `template.columns.text` 那可以自行修改成您想讓機器人回復模板的文字。
***PS：文字最大 120 個字符 (無設定圖片或標題)、文字最大 60 個字符 (有設定圖片或標題)***
- 在 `template.columns.actions.type` 那可以使用的功能為 `postback` 、 `message` 、 `uri`。
- 判斷式中的 `$message['text']` 為使用者傳送的文字，您可自行修改判斷式。

### 範例圖
![](http://i.imgur.com/akCtYO6.png)

### 類型：image_carousel
我們要讓機器人回傳圖片輪播模板訊息，Json 格式如下：
```json
{
    "type": "template",
    "altText": "Example image carousel template",
    "template": {
        "type": "image_carousel",
        "columns": [
            {
                "imageUrl": "https://api.reh.tw/line/bot/example/assets/images/example_1-1.jpg",
                "action": {
                    "type": "postback",
                    "label": "Pb example",
                    "data": "action=buy&itemid=123"
                }
            },
            {
                "imageUrl": "https://api.reh.tw/line/bot/example/assets/images/example_1-1.jpg",
                "action": {
                    "type": "message",
                    "label": "Msg example",
                    "text": "Message example"
                }
            },
            {
                "imageUrl": "https://api.reh.tw/line/bot/example/assets/images/example_1-1.jpg",
                "action": {
                    "type": "uri",
                    "label": "Uri example",
                    "uri": "https://github.com/GoneTone/line-example-bot-php"
                }
            }
        ]
    }
}
```

當機器人收到關鍵字訊息 `image carousel template` 或 `圖片輪播模板`，則回傳圖片輪播模板，PHP 的寫法如下：
```php
if (strtolower($message['text']) == "image carousel template" || $message['text'] == "圖片輪播模板") {
    $client->replyMessage(array(
        'replyToken' => $event['replyToken'],
        'messages' => array(
            array(
                'type' => 'template', // 訊息類型 (模板)
                'altText' => 'Example image carousel template', // 替代文字
                'template' => array(
                    'type' => 'image_carousel', // 類型 (圖片輪播)
                    'columns' => array(
                        array(
                            'imageUrl' => 'https://api.reh.tw/line/bot/example/assets/images/example_1-1.jpg', // 圖片網址
                            'action' => array(
                                'type' => 'postback', // 類型 (回傳)
                                'label' => 'Pb example', // 標籤
                                'data' => 'action=buy&itemid=123' // 資料
                            )
                        ),
                        array(
                            'imageUrl' => 'https://api.reh.tw/line/bot/example/assets/images/example_1-1.jpg', // 圖片網址
                            'action' => array(
                                'type' => 'message', // 類型 (訊息)
                                'label' => 'Msg example', // 標籤
                                'text' => 'Message example' // 用戶發送文字
                            )
                        ),
                        array(
                            'imageUrl' => 'https://api.reh.tw/line/bot/example/assets/images/example_1-1.jpg', // 圖片網址
                            'action' => array(
                                'type' => 'uri', // 類型 (連結)
                                'label' => 'Uri example', // 標籤
                                'uri' => 'https://github.com/GoneTone/line-example-bot-php' // 連結網址
                            )
                        )
                    )
                )
            )
        )
    ));
}
```

- 在 `type` 那我們設定 `template`，代表訊息類型為模板。
- 在 `altText` 那可以自行修改成您想讓機器人回復圖片輪播模板的替代文字。
***文字最大 400 個字元***
- 在 `template.type` 那可以使用的樣式為 `buttons` 、 `confirm` 、 `carousel` 、 `image_carousel`，我們設定為 `image_carousel`，代表訊息類型為按鈕模板。
- 在 `template.columns.imageUrl` 那可以自行修改成您想讓機器人回復模板的圖片網址。
***PS：必須是 https 加密、網址最大 1000 個字符、圖片寬高比 1:1 、圖片最大寬度：1024 像素、圖片大小最大 1 MB，<不一定需要>***
- 在 `template.columns.actions.type` 那可以使用的功能為 `postback` 、 `message` 、 `uri`。
- 在 `template.columns.actions.label` 那可以自行修改成您想讓機器人回復模板的圖片標籤。
***文字最大 12 個字元***
- 在 `template.columns.actions.data` 那可以自行修改成您想讓機器人回復模板的圖片 postback 資料。
***文字最大 300 個字元***
- 在 `template.columns.actions.text` 那可以自行修改成您想讓機器人回復模板的圖片訊息。
***文字最大 300 個字元***
- 在 `template.columns.actions.uri` 那可以自行修改成您想讓機器人回復模板的圖片連結。
***文字最大 1000 個字元***
- 判斷式中的 `$message['text']` 為使用者傳送的文字，您可自行修改判斷式。

### 範例圖
![](https://i.imgur.com/WytxOgi.jpg)

官方文檔：https://developers.line.biz/en/reference/messaging-api#template-messages