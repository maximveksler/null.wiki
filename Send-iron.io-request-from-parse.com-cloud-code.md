```js
            // Handle the notification to iron.io for a job that requires facebook sharing.
            if(pending_video.get('shareToInstructions')) {
                shareToInstructions = pending_video.get('shareToInstructions');

                if(shareToInstructions.facebook) {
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
                        ‘Authorization': ‘OAuth ———————————————————————————‘
                      },
                      "url": 'https://worker-aws-us-east-1.iron.io/2/projects/101010101010011001010101010/tasks',
                      body: JSON.stringify(ironio_request),
                      success: function(httpResponse) {
                        console.log(httpResponse.text);
                      },
                      error: function(httpResponse) {
                        console.error('Request failed with response code ' + JSON.stringify(httpResponse));
                      }
                    });   
                }
            }
```