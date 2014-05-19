# Parse Cloud Code to iron.io REST request

```js
// Handle the notification to iron.io for a job that requires facebook sharing.
ironio_request = {
    tasks: [{
        code_name: "share_to_facebook",
        payload: JSON.stringify({
            fb_long_live_oauth: shareToInstructions.facebook,
            MASTER: pending_video.get('master')
        })
    }]
  }


console.log("Sending share to facebook request " + JSON.stringify(ironio_request));
Parse.Cloud.httpRequest({
  "method": 'POST',
  "headers": {
    'Content-Type': 'application/json',
    'Authorization': 'OAuth <<OAuth Token>>'
  },
  "url": 'https://worker-aws-us-east-1.iron.io/2/projects/<<Worker Id>>/tasks',
  body: JSON.stringify(ironio_request),
  success: function(httpResponse) {
    console.log(httpResponse.text);
  },
  error: function(httpResponse) {
    console.error('Request failed with response code ' + JSON.stringify(httpResponse));
  }
});   

```