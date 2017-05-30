## Classes

<dl>
<dt><a href="#MultipartStream">MultipartStream</a></dt>
<dd></dd>
</dl>

## Constants

<dl>
<dt><a href="#GraphApiError">GraphApiError</a> : <code><a href="#GraphApiError">GraphApiError</a></code></dt>
<dd><p>Error to be thrown for Graph API exceptions and errors. The original response
with all error details is stored in the <code>response</code> property.</p>
</dd>
<dt><a href="#FBMessenger">FBMessenger</a> : <code><a href="#FBMessenger">FBMessenger</a></code></dt>
<dd><p>A Facebook Messenger bot client. It manages the HTTPS-based communication with the API endpoint
and handles potential error. The supported Graph API level is v2.9.</p>
</dd>
</dl>

<a name="MultipartStream"></a>

## MultipartStream
**Kind**: global class  

* [MultipartStream](#MultipartStream)
    * [new MultipartStream(name, source)](#new_MultipartStream_new)
    * [.name](#MultipartStream+name)
    * [.stream](#MultipartStream+stream) : <code>io.Stream</code> \| <code>fs.Path</code>

<a name="new_MultipartStream_new"></a>

### new MultipartStream(name, source)
Object to wrap file uploads to the Graph API via `multipart/form-data`.
The input can be a `Stream` for binary reading or a `Path` to the file.


| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | the name of the file |
| source | <code>io.Stream</code> \| <code>fs.Path</code> | input binary stream or a path to the file |

<a name="MultipartStream+name"></a>

### multipartStream.name
Name of the file

**Kind**: instance property of [<code>MultipartStream</code>](#MultipartStream)  
<a name="MultipartStream+stream"></a>

### multipartStream.stream : <code>io.Stream</code> \| <code>fs.Path</code>
Input source or path

**Kind**: instance property of [<code>MultipartStream</code>](#MultipartStream)  
<a name="GraphApiError"></a>

## GraphApiError : [<code>GraphApiError</code>](#GraphApiError)
Error to be thrown for Graph API exceptions and errors. The original response
with all error details is stored in the `response` property.

**Kind**: global constant  

* [GraphApiError](#GraphApiError) : [<code>GraphApiError</code>](#GraphApiError)
    * [.message](#GraphApiError+message)
    * [.response](#GraphApiError+response)

<a name="GraphApiError+message"></a>

### graphApiError.message
The error message.

**Kind**: instance property of [<code>GraphApiError</code>](#GraphApiError)  
<a name="GraphApiError+response"></a>

### graphApiError.response
Original response JSON returned by the Graph API.

**Kind**: instance property of [<code>GraphApiError</code>](#GraphApiError)  
<a name="FBMessenger"></a>

## FBMessenger : [<code>FBMessenger</code>](#FBMessenger)
A Facebook Messenger bot client. It manages the HTTPS-based communication with the API endpoint
and handles potential error. The supported Graph API level is v2.9.

**Kind**: global constant  

| Param | Type | Description |
| --- | --- | --- |
| pageAccessToken | <code>string</code> | the bot's access token to a Facebook page |
| batched | <code>boolean</code> | batch requests into a single Graph API call until `.sendBatch()` is called.                          Note: `MultipartStream` attachments can't be batched and are immediately sent. |


* [FBMessenger](#FBMessenger) : [<code>FBMessenger</code>](#FBMessenger)
    * [.sendBatch()](#FBMessenger+sendBatch)
    * [.sendSenderAction(id, action)](#FBMessenger+sendSenderAction)
    * [.sendTextMessage(id, messageText, notificationType, tag)](#FBMessenger+sendTextMessage)
    * [.sendReusableAttachment(id, type, attachment, notificationType, tag)](#FBMessenger+sendReusableAttachment)
    * [.sendImageAttachment(id, image, reusable, notificationType, tag)](#FBMessenger+sendImageAttachment)
    * [.sendAudioAttachment(id, audio, reusable, notificationType, tag)](#FBMessenger+sendAudioAttachment)
    * [.sendVideoAttachment(id, video, reusable, notificationType, tag)](#FBMessenger+sendVideoAttachment)
    * [.sendFileAttachment(id, file, reusable, notificationType, tag)](#FBMessenger+sendFileAttachment)
    * [.sendGenericTemplate(id, elements, notificationType, sharable, imageAspectRatio, tag)](#FBMessenger+sendGenericTemplate)
    * [.sendButtonTemplate(id, text, buttons, sharable, notificationType, tag)](#FBMessenger+sendButtonTemplate)
    * [.sendAdvancedTemplate(id, payload, notificationType, tag)](#FBMessenger+sendAdvancedTemplate)
    * [.sendQuickReplies(id, attachmentOrText, quickReplies, reusable, notificationType, tag)](#FBMessenger+sendQuickReplies)
    * [.setGreetingText(greetings)](#FBMessenger+setGreetingText)
    * [.setGetStartedButton(payloadString)](#FBMessenger+setGetStartedButton)
    * [.setPersistentMenu(menuItems)](#FBMessenger+setPersistentMenu)
    * [.getUserProfile(userId, fields)](#FBMessenger+getUserProfile)
    * [.whitelistDomains(domains)](#FBMessenger+whitelistDomains)
    * [.setAccountLinkUrl(accountLinkingUrl)](#FBMessenger+setAccountLinkUrl)
    * [.setAudienceType(audienceType, countries)](#FBMessenger+setAudienceType)
    * [.setHomeUrl(homeUrl)](#FBMessenger+setHomeUrl)
    * [.deleteProfileFields(fields)](#FBMessenger+deleteProfileFields)
    * [.getDailyUniqueActiveThreads()](#FBMessenger+getDailyUniqueActiveThreads)
    * [.getDailyUniqueConversations()](#FBMessenger+getDailyUniqueConversations)
    * [.getMessengerCode(type, imageSize, ref)](#FBMessenger+getMessengerCode) ⇒ <code>string</code>
    * [.uploadAttachment(type, url)](#FBMessenger+uploadAttachment) ⇒ <code>string</code>

<a name="FBMessenger+sendBatch"></a>

### fbMessenger.sendBatch()
Sends all queued requests if the client operates in the batched request mode. The Graph API v2.8 accepts up to
50 sub-request per batch request.

**Kind**: instance method of [<code>FBMessenger</code>](#FBMessenger)  
**See**: <a href="https://developers.facebook.com/docs/graph-api/making-multiple-requests">Graph API - Making Batch Requests</a>  
**Example**  
```js
const bot = new FBMessenger("my-page-token", true);
for (let i = 1; i <= 50; i++) {
  bot.sendTextMessage(userId, "A message #" + i);
}
bot.sendBatch();
```
<a name="FBMessenger+sendSenderAction"></a>

### fbMessenger.sendSenderAction(id, action)
Sends a typing indicators or send read receipts to the given user id.

**Kind**: instance method of [<code>FBMessenger</code>](#FBMessenger)  
**See**: <a href="https://developers.facebook.com/docs/messenger-platform/send-api-reference/sender-actions">Messenger Platform - Sender Actions</a>  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>string</code> | recipient user id |
| action | <code>string</code> | the specific sender action to send: `mark_seen`, `typing_on`, or `typing_off` |

<a name="FBMessenger+sendTextMessage"></a>

### fbMessenger.sendTextMessage(id, messageText, notificationType, tag)
Sends a plain text message to the user.

**Kind**: instance method of [<code>FBMessenger</code>](#FBMessenger)  
**See**: <a href="https://developers.facebook.com/docs/messenger-platform/send-api-reference/text-message">Messenger Platform - Text Message</a>  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>string</code> | recipient user id |
| messageText | <code>string</code> | the message text |
| notificationType | <code>string</code> | push notification type, defaults to `REGULAR` |
| tag | <code>string</code> | message tag to send outside the 24+1 time window |

<a name="FBMessenger+sendReusableAttachment"></a>

### fbMessenger.sendReusableAttachment(id, type, attachment, notificationType, tag)
Sends an reusable attachment to the user.

**Kind**: instance method of [<code>FBMessenger</code>](#FBMessenger)  
**See**: <a href="https://developers.facebook.com/docs/messenger-platform/send-api-reference#attachment_reuse">Messenger Platform - Attachment Reuse</a>  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>string</code> | recipient user id |
| type | <code>string</code> | the Send API content type of the reusable attachment |
| attachment | <code>string</code> | the id of the reusable attachment |
| notificationType | <code>string</code> | push notification type, defaults to `REGULAR`. |
| tag | <code>string</code> | message tag to send outside the 24+1 time window |

**Example**  
```js
bot.sendReusableAttachment(userId, "image", "1234567890");
```
<a name="FBMessenger+sendImageAttachment"></a>

### fbMessenger.sendImageAttachment(id, image, reusable, notificationType, tag)
Sends an image attachment via uploading them or sharing a URL to the image.
Supported formats are `jpg`, `png` and `gif`.

**Kind**: instance method of [<code>FBMessenger</code>](#FBMessenger)  
**See**: <a href="https://developers.facebook.com/docs/messenger-platform/send-api-reference/image-attachment">Messenger Platform - Image Attachment</a>  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>string</code> | recipient user id |
| image | <code>string</code> \| [<code>MultipartStream</code>](#MultipartStream) | the image to send via URL or multipart stream |
| reusable | <code>boolean</code> | true if the image can be cached by Facebook, defaults to false |
| notificationType | <code>string</code> | push notification type, defaults to `REGULAR`. |
| tag | <code>string</code> | message tag to send outside the 24+1 time window |

**Example**  
```js
// via multipart upload
let {Path} = require("fs");
let filePath = new Path(module.resolve("/path/to/photo.jpg"));
let multipart = new MultipartStream("photo.jpg", filePath);
bot.sendImageAttachment(userId, multipart);

// via URL
bot.sendImageAttachment(userId, "http://example.org/photo.jpg");
```
<a name="FBMessenger+sendAudioAttachment"></a>

### fbMessenger.sendAudioAttachment(id, audio, reusable, notificationType, tag)
Sends an image attachment via uploading them or sharing a URL to the recording.
Supported format is `mp3`.

**Kind**: instance method of [<code>FBMessenger</code>](#FBMessenger)  
**See**: <a href="https://developers.facebook.com/docs/messenger-platform/send-api-reference/audio-attachment">Messenger Platform - Audio Attachment</a>  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>string</code> | recipient user id |
| audio | <code>string</code> \| [<code>MultipartStream</code>](#MultipartStream) | the audio file to send via URL or multipart stream |
| reusable | <code>boolean</code> | true if the audio can be cached by Facebook, defaults to false |
| notificationType | <code>string</code> | push notification type, defaults to `REGULAR`. |
| tag | <code>string</code> | message tag to send outside the 24+1 time window |

**Example**  
```js
// via multipart upload
let {Path} = require("fs");
let filePath = new Path(module.resolve("/path/to/music.mp3"));
let multipart = new MultipartStream("music.mp3", filePath);
bot.sendAudioAttachment(userId, multipart);

// via URL
bot.sendAudioAttachment(userId, "http://orf.at/fm4.mp3");
```
<a name="FBMessenger+sendVideoAttachment"></a>

### fbMessenger.sendVideoAttachment(id, video, reusable, notificationType, tag)
Sends an image attachment via uploading them or sharing a URL to the video.
Supported format is `mp4`.

**Kind**: instance method of [<code>FBMessenger</code>](#FBMessenger)  
**See**: <a href="https://developers.facebook.com/docs/messenger-platform/send-api-reference/video-attachment">Messenger Platform - Video Attachment</a>  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>string</code> | recipient user id |
| video | <code>string</code> \| [<code>MultipartStream</code>](#MultipartStream) | the video to send via URL or multipart stream |
| reusable | <code>boolean</code> | true if the video can be cached by Facebook, defaults to false |
| notificationType | <code>string</code> | push notification type, defaults to `REGULAR`. |
| tag | <code>string</code> | message tag to send outside the 24+1 time window |

**Example**  
```js
// via multipart upload
let {Path} = require("fs");
let filePath = new Path(module.resolve("/path/to/video.mp4"));
let multipart = new MultipartStream("video.mp4", filePath);
bot.sendVideoAttachment(userId, multipart);

// via URL
bot.sendVideoAttachment(userId, "http://orf.at/orfIII.mp4");
```
<a name="FBMessenger+sendFileAttachment"></a>

### fbMessenger.sendFileAttachment(id, file, reusable, notificationType, tag)
Sends a file to download via upload or by providing an URL to the file.

**Kind**: instance method of [<code>FBMessenger</code>](#FBMessenger)  
**See**: <a href="https://developers.facebook.com/docs/messenger-platform/send-api-reference/file-attachment">Messenger Platform - File Attachment</a>  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>string</code> | recipient user id |
| file | <code>string</code> \| [<code>MultipartStream</code>](#MultipartStream) | the file to send via URL or multipart stream |
| reusable | <code>boolean</code> | true if the file can be cached by Facebook, defaults to false |
| notificationType | <code>string</code> | push notification type, defaults to `REGULAR`. |
| tag | <code>string</code> | message tag to send outside the 24+1 time window |

<a name="FBMessenger+sendGenericTemplate"></a>

### fbMessenger.sendGenericTemplate(id, elements, notificationType, sharable, imageAspectRatio, tag)
Sends a generic template with images in a horizontal scrollable carousel of items.

**Kind**: instance method of [<code>FBMessenger</code>](#FBMessenger)  
**See**: <a href="https://developers.facebook.com/docs/messenger-platform/send-api-reference/generic-template">Messenger Platform - Generic Template</a>  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>string</code> | recipient user id |
| elements | <code>Array</code> | horizontal scrollable carousel of items. |
| notificationType | <code>string</code> | push notification type, defaults to `REGULAR`. |
| sharable | <code>boolean</code> | if false it disables the share button in Messenger client, defaults to true |
| imageAspectRatio | <code>string</code> | aspect ratio used to render images, must be `horizontal` or `square`, defaults to `horizontal` |
| tag | <code>string</code> | message tag to send outside the 24+1 time window |

**Example**  
```js
bot.sendGenericTemplate(message.sender.id, [
  {
    "title":"„Pokemon Go“: Headline",
    "image_url":"http://orf.at/4699402.jpg",
    "subtitle":"Pikachu und Co. erobern erneut die Welt.",
    "buttons":[
      {
        "type":"web_url",
        "url":"http://orf.at/stories/2349101/",
        "title":"Story lesen \uD83D\uDC53"
      },
      {
        "type":"postback",
        "title":"Mehr zu Pokemon Go",
        "payload": "news:stories:pokemongo"
      }
    ]
  },
  {
    "title":"Alles steht Kopf",
    "image_url":"http://orf.at/pixar.jpg",
    "subtitle":"„Alles steht Kopf“ spielt im Hirn.",
    "buttons":[
      {
        "type":"web_url",
        "url":"http://orf.at/stories/2300732/",
        "title":"Story lesen \uD83D\uDC53"
      },
      {
        "type":"postback",
        "title":"Mehr über Pixar",
        "payload": "news:stories:pixar"
      }
    ]
  }
]);
```
<a name="FBMessenger+sendButtonTemplate"></a>

### fbMessenger.sendButtonTemplate(id, text, buttons, sharable, notificationType, tag)
Sends a text and buttons attachment to request input from the user.

**Kind**: instance method of [<code>FBMessenger</code>](#FBMessenger)  
**See**: <a href="https://developers.facebook.com/docs/messenger-platform/send-api-reference/button-template">Messenger Platform - Button Template</a>  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>string</code> | recipient user id |
| text | <code>string</code> | the text at the top of the buttons |
| buttons | <code>Array</code> | an array of buttons |
| sharable | <code>boolean</code> | if false it disables the share button in Messenger client, defaults to true |
| notificationType | <code>string</code> | push notification type, defaults to `REGULAR`. |
| tag | <code>string</code> | message tag to send outside the 24+1 time window |

**Example**  
```js
bot.sendButtonTemplate(userId, "Who will win?", [
  {
    "type": "postback",
    "title": "Austria",
    "payload": "vote:austria"
  },
  {
    "type": "postback",
    "title": "Germany",
    "payload": "vote:germay"
  },
  {
    "type":"web_url",
    "url":"http://sport.ORF.at",
    "title":"Visit sport.ORF.at"
  }
]);
```
<a name="FBMessenger+sendAdvancedTemplate"></a>

### fbMessenger.sendAdvancedTemplate(id, payload, notificationType, tag)
Sends a template with the provided payload. This is useful to send list templates, receipt templates, airline
templates, or other specific templates not covered by the generic and button template call.

**Kind**: instance method of [<code>FBMessenger</code>](#FBMessenger)  
**See**

- <a href="https://developers.facebook.com/docs/messenger-platform/send-api-reference/list-template">Messenger Platform - List Template</a>
- <a href="https://developers.facebook.com/docs/messenger-platform/send-api-reference/receipt-template">Messenger Platform - Receipt Template</a>
- <a href="https://developers.facebook.com/docs/messenger-platform/send-api-reference/airline-itinerary-template">Messenger Platform - Airline Itinerary Template</a>
- <a href="https://developers.facebook.com/docs/messenger-platform/send-api-reference/airline-boardingpass-template">Messenger Platform - Boarding Pass Template</a>


| Param | Type | Description |
| --- | --- | --- |
| id | <code>string</code> | recipient user id |
| payload | <code>Object</code> | the payload depending on the template to send |
| notificationType | <code>string</code> | push notification type, defaults to `REGULAR`. |
| tag | <code>string</code> | message tag to send outside the 24+1 time window |

**Example**  
```js
bot.sendAdvancedTemplate(message.sender.id, {
  "template_type": "airline_checkin",
  "intro_message": "Check-in is available now!",
  "locale": "en_US",
  "pnr_number": "XYZDD",
  "flight_info": [
    {
      "flight_number": "RG1234",
      "departure_airport": {
        "airport_code": "VIE",
        "city": "Vienna International Airport",
        "terminal": "T3",
        "gate": "F16"
      },
      "arrival_airport": {
        "airport_code": "TSR",
        "city": "Timișoara",
        "terminal": "T1",
        "gate": "G1"
      },
      "flight_schedule": {
        "boarding_time": "2016-12-24T10:00",
        "departure_time": "2016-12-24T11:00",
        "arrival_time": "2016-12-24T12:10"
      }
    }
  ],
  "checkin_url": "https:\/\/www.orf.at"
);
```
<a name="FBMessenger+sendQuickReplies"></a>

### fbMessenger.sendQuickReplies(id, attachmentOrText, quickReplies, reusable, notificationType, tag)
Sends a quick reply to present buttons to the user.

**Kind**: instance method of [<code>FBMessenger</code>](#FBMessenger)  
**See**: <a href="https://developers.facebook.com/docs/messenger-platform/send-api-reference/quick-replies">Messenger Platform - Quick Replies</a>  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>string</code> | recipient user id |
| attachmentOrText | <code>string</code> \| [<code>MultipartStream</code>](#MultipartStream) | attachment for the message |
| quickReplies | <code>Array</code> | the provided quick replies |
| reusable | <code>boolean</code> | true if the attachment can be cached by Facebook, defaults to false |
| notificationType | <code>string</code> | push notification type, defaults to `REGULAR`. |
| tag | <code>string</code> | message tag to send outside the 24+1 time window |

**Example**  
```js
bot.sendQuickReplies(message.sender.id, "http://orf.at/animated.gif", [
  {
    "content_type": "text",
    "title": "WTF?!",
    "payload": "quick:wtf:" + Date.now()
  },
  {
    "content_type": "text",
    "title": "Cool!",
    "payload": "quick:cool:" + Date.now()
  }
]);
```
<a name="FBMessenger+setGreetingText"></a>

### fbMessenger.setGreetingText(greetings)
Sets the thread greeting text for the start of a conversation with the bot.

**Kind**: instance method of [<code>FBMessenger</code>](#FBMessenger)  
**See**: <a href="https://developers.facebook.com/docs/messenger-platform/messenger-profile/greeting-text">Messenger Platform - Greeting Text</a>  

| Param | Type | Description |
| --- | --- | --- |
| greetings | <code>string</code> | an array of greetings in different locales |

**Example**  
```js
bot.setThreadGreetingText([
  {
    "locale": "default",
    "text": "Hello World!"
  },
  {
    "locale": "en_US",
    "text": "Hello USA!"
  }
]);
```
<a name="FBMessenger+setGetStartedButton"></a>

### fbMessenger.setGetStartedButton(payloadString)
Sets a Get Started button for the welcome screen.

**Kind**: instance method of [<code>FBMessenger</code>](#FBMessenger)  
**See**: <a href="https://developers.facebook.com/docs/messenger-platform/messenger-profile/get-started-button">Messenger Platform - Get Started Button</a>  

| Param | Type | Description |
| --- | --- | --- |
| payloadString | <code>string</code> | the payload string to reply to the bot |

**Example**  
```js
let payloadString = JSON.stringify({ event: "user_pressed_started" });
bot.setThreadGetStartedButton(payloadString);
```
<a name="FBMessenger+setPersistentMenu"></a>

### fbMessenger.setPersistentMenu(menuItems)
Sets a persistent menu always available for a user. This menu should contain top-level actions that users can
enact at any point. You must set up a "Get Started" button if you also wish to use persistent menu.
`call_to_actions` is limited to 3 items for the top level, and 5 items for any submenus.

_This method changed from 2.x to 3.x due the new Messenger APIs._

**Kind**: instance method of [<code>FBMessenger</code>](#FBMessenger)  
**See**: <a href="https://developers.facebook.com/docs/messenger-platform/messenger-profile/persistent-menu">Messenger Platform - Persistent Menu</a>  

| Param | Type | Description |
| --- | --- | --- |
| menuItems | <code>Array</code> | an array menus; each menu requires a specified locale and an array of call to action items,                      and an optional composer input setting |

**Example**  
```js
bot.setPersistentMenu([
  {
    "locale": "default",
    "composer_input_disabled": true,
    "call_to_actions": [
      {
        "type": "postback",
        "title": "Current News",
        "payload": "read:news"
      },
      {
        "type": "postback",
        "title": "Bundesliga Results",
        "payload": "read:buli.results"
      },
      {
        "type": "web_url",
        "url": "http://sport.ORF.at",
        "title": "Visit sport.ORF.at"
      },
      {
        "title": "About",
        "type": "nested",
        "call_to_actions": [
           {
             "type":"web_url",
             "url":"http://sport.ORF.at/about/",
             "title": "About Sport"
          },
          {
             "type":"web_url",
             "url":"http://news.ORF.at/about/",
             "title":"About News"
          }
        ]
      }
    ]
  },
  {
    "locale": "de",
    "composer_input_disabled": false,
    "call_to_actions": [
      {
        "type": "postback",
        "title": "Aktuelle Nachrichten",
        "payload": "read:news"
      },
      {
        "type": "postback",
        "title": "Fußballspiele",
        "payload": "read:buli.results"
      },
      {
        "type":"web_url",
        "url":"http://sport.ORF.at",
        "title":"Visit sport.ORF.at"
      }
    ]
  }
]);
```
<a name="FBMessenger+getUserProfile"></a>

### fbMessenger.getUserProfile(userId, fields)
Gets basic public accessible user profile information.

**Kind**: instance method of [<code>FBMessenger</code>](#FBMessenger)  

| Param | Type | Description |
| --- | --- | --- |
| userId | <code>string</code> | the user's id |
| fields | <code>Array</code> | optional fields to retrieve. |

**Example**  
```js
bot.getUserProfile(userId, ["locale", "timezone"]);
```
<a name="FBMessenger+whitelistDomains"></a>

### fbMessenger.whitelistDomains(domains)
Whitelists an array of domains as suitable for Web Views and other plugins. Up to 10 domains allowed.

**Kind**: instance method of [<code>FBMessenger</code>](#FBMessenger)  
**See**: <a href="https://developers.facebook.com/docs/messenger-platform/messenger-profile/domain-whitelisting">Messenger Platform - Domain Whitelisting</a>  

| Param | Type | Description |
| --- | --- | --- |
| domains | <code>Array</code> | a list of domains to whitelist |

**Example**  
```js
bot.whitelistDomains(["https://orf.at", "https://ringojs.org"]);
```
<a name="FBMessenger+setAccountLinkUrl"></a>

### fbMessenger.setAccountLinkUrl(accountLinkingUrl)
Allows to specify an `account_linking_url</url>

**Kind**: instance method of [<code>FBMessenger</code>](#FBMessenger)  
**See**: <a href="https://developers.facebook.com/docs/messenger-platform/messenger-profile/account-linking-url">Messenger Platform - Account Linking</a>  

| Param | Type | Description |
| --- | --- | --- |
| accountLinkingUrl | <code>string</code> | the authentication callback URL |

**Example**  
```js
bot.setAccountLinkUrl("https://auth.example.org/foo/bar.aspx");
```
<a name="FBMessenger+setAudienceType"></a>

### fbMessenger.setAudienceType(audienceType, countries)
Lets specify target audiences for the bot.

**Kind**: instance method of [<code>FBMessenger</code>](#FBMessenger)  
**See**: <a href="https://developers.facebook.com/docs/messenger-platform/messenger-profile/target-audience">Messenger Platform - Target Audience</a>  

| Param | Type | Description |
| --- | --- | --- |
| audienceType | <code>string</code> | the audience type to set; valid values are                              `all`, `custom`, or `none` |
| countries | <code>object</code> | the country object containing a whitelist or a blacklist property |

**Example**  
```js
bot.setAudienceType("custom", {
  "whitelist": ["DE", "AT", "CH"]
});

bot.setAudienceType("all");
```
<a name="FBMessenger+setHomeUrl"></a>

### fbMessenger.setHomeUrl(homeUrl)
Enables a chat extension in the composer drawer.

**Kind**: instance method of [<code>FBMessenger</code>](#FBMessenger)  
**See**: <a href="https://developers.facebook.com/docs/messenger-platform/messenger-profile/home-url">Messenger Platform - Home URL</a>  

| Param | Type | Description |
| --- | --- | --- |
| homeUrl | <code>object</code> | a home url object with the required properties url, web view ratio, and testing status |

**Example**  
```js
bot.setHomeUrl({
  "url": "https://dev.orf.at/",
  "webview_height_ratio": "tall",
  "webview_share_button": "show",
  "in_test": true
});
```
<a name="FBMessenger+deleteProfileFields"></a>

### fbMessenger.deleteProfileFields(fields)
Allows to delete specific fields of the bot's messenger profile.

**Kind**: instance method of [<code>FBMessenger</code>](#FBMessenger)  

| Param | Type | Description |
| --- | --- | --- |
| fields | <code>Array</code> | fields to unset |

**Example**  
```js
bot.deleteProfileFields(["home_url"]);
```
<a name="FBMessenger+getDailyUniqueActiveThreads"></a>

### fbMessenger.getDailyUniqueActiveThreads()
Retrieves the daily unique active thread count metric via the Pages Insights API.

**Kind**: instance method of [<code>FBMessenger</code>](#FBMessenger)  
**See**: <a href="https://developers.facebook.com/docs/messenger-platform/insights/page-messaging">Messenger Platform - Page Messaging Insights</a>  
**Example**  
```js
const duatc = bot.getDailyUniqueActiveThreads();
```
<a name="FBMessenger+getDailyUniqueConversations"></a>

### fbMessenger.getDailyUniqueConversations()
Retrieves the daily unique conversation count via the Pages Insights API.

**Kind**: instance method of [<code>FBMessenger</code>](#FBMessenger)  
**See**: <a href="https://developers.facebook.com/docs/messenger-platform/insights/page-messaging">Messenger Platform - Page Messaging Insights</a>  
**Example**  
```js
const duc = bot.getDailyUniqueConversations();
```
<a name="FBMessenger+getMessengerCode"></a>

### fbMessenger.getMessengerCode(type, imageSize, ref) ⇒ <code>string</code>
Get the messenger code for the current page.

**Kind**: instance method of [<code>FBMessenger</code>](#FBMessenger)  
**Returns**: <code>string</code> - the URL of the Messenger code or null  
**See**: <a href="https://developers.facebook.com/docs/messenger-platform/messenger-code">Messenger Platform - Messenger Code</a>  

| Param | Type | Description |
| --- | --- | --- |
| type | <code>string</code> | optional the code type to generate; default is `standard` |
| imageSize | <code>string</code> | optional image size of the code; defaults to 1000 |
| ref | <code>string</code> | optional referral parameter containing only `a-z A-Z 0-9 +/=-.:_` |

**Example**  
```js
const url = bot.getMessengerCode();
```
<a name="FBMessenger+uploadAttachment"></a>

### fbMessenger.uploadAttachment(type, url) ⇒ <code>string</code>
Uploads an reusable attachment that you may later send out to many users. Even if the method is named
_uploadAttachment_ you must specify it as an URL and not as an multipart attachment.

**Kind**: instance method of [<code>FBMessenger</code>](#FBMessenger)  
**Returns**: <code>string</code> - the reusable non-expiring attachment id  
**See**: <a href="https://developers.facebook.com/docs/messenger-platform/send-api-reference/attachment-upload">Messenger Platform - Attachment Upload</a>  

| Param | Type | Description |
| --- | --- | --- |
| type | <code>string</code> | media type of the attachment, must be `image`, `audio`,                      `video`, or `file` |
| url | <code>string</code> | url of the attachment where the Messenger platform can fetch from |

**Example**  
```js
const attachmentId = bot.uploadAttachment("image", "https://example.org/foo.jpg");
```
