**# This Wiki is to document API and Sample calls**

APIs used from
- Record RTC library
- RTC Multi connection library


Sample Calls:
- var connection = new RTCMultiConnection();
- connection.session = {
    audio: true,
    video: false,
    data: true
 };

- connection.mediaConstraints = {
     audio: true,
     video: false,
     data: true
 };
- connection.openOrJoin(id);

- connection.onmessage = function(event) {
 };

