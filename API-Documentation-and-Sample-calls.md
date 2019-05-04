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
/* GET customer page. */
- router.get('/', function(req, res, next) {
  var username=req.query.username;
  res.render('customer', { user: username });
});

- router.get('/signin',customercontroller.signin);

/* GET driver page. */
- router.get('/', function(req, res, next) {
  var username=req.query.username;
  res.render('Driver', { user: username });
});

- router.get('/signin',drivercontroller.signin);

 /* GET home page. */
- router.get('/', function(req, res, next) {
  res.render('homepage', { title: 'Express' });
});

- router.get('/findroomid',journeycontroller.findroomid);
- router.get('/findjourneys',journeycontroller.findjourneys);
- router.get('/subscribejourney',journeycontroller.subscribejourney);
- router.post('/updatecuststatus',journeycontroller.updatecuststatus);
- router.get('/retrievecuststatus',journeycontroller.retrievecuststatus);

- router.post('/addvn',voicecontroller.addvn);
- router.post('/addplayedvn',voicecontroller.addplayedvn);
- router.post('/listenedtovn',voicecontroller.listened);
- router.get('/retrievelisteners',voicecontroller.retrievelisteners);
