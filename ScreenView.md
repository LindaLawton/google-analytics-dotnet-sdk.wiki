Screenviews are sent when a user views a screen on your app.  This is a simple class that will create a hit and send it.

- screenview hits can only be sent to mobile google analytics accounts.
- [ScreenName](https://developers.google.com/analytics/devguides/collection/protocol/v1/parameters#cd) must be sent.
- Response is always a gif. Google analytics does not notify you of failure.  see note below

```
class ScreenViewHitSender
    {
        public static bool Send(ITracker tracker)
        {
            var hit = new ScreenViewHit("Home")
            {
                UserId = "123456"               
            };

            var request = (Hitrequest)tracker.CreateHitRequest(hit);
            var collectRequest = Task.Run(() => request.ExecuteCollectAsync());
            collectRequest.Wait();
            return true;
        }
    }
```

_Note: Google analytics doesn't actually verify that the it was sent.  You will receive a gif back with every hit even if it fails.  You should do a debug test on your hits in testing before going to production and sending the actual hits._
