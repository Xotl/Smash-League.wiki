You must have installed Docker & VSCode. Then jsut got to debug tab in VSCode and select `Run Express server` then hit run.

You also need to paste your tokens inside the `.env` before running. Check the `.env.TEMPLATE` file as example.

Once you have it running locally, just make a POST request to the root `/` with a valid slack event.

Currently the bot is subscribed to the next events:
* [`app_mention` event](https://api.slack.com/events/app_mention)
* [`member_joined_channel` event](https://api.slack.com/events/member_joined_channel) 


Here's a simplified example of an `app_mention` event that should work:

```javascript
{
	"type": "prueba",
	"event_id": "Prueba6",// must be different every time
	"event": {
                // Indicates the ts of the message/event
		"ts": "1583256721.241400",

                 // This field is optional and indicates if the message is a thread already or not
		"thread_ts": "1583254358.238100",

                // User id from Slack
		"user": "U8THDCVJ7",

                // Text of the message in case the event is a message
    	        "text": "¿a quién puedo retar?"
	}
}
``` 