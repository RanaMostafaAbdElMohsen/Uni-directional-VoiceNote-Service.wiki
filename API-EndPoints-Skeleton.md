Documentation of API Endpoints Skeleton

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

- connection.onmessage = function(event) {};

- router.get('/', function(req, res, next) {
  var username=req.query.username;
  res.render('customer', { user: username });
});

- router.get('/signin',customercontroller.signin);

- router.get('/', function(req, res, next) {
  var username=req.query.username;
  res.render('Driver', { user: username });
});

- router.get('/signin',drivercontroller.signin);
- router.get('/', function(req, res, next) {
  res.render('homepage', { title: 'Express' });
});
- router.get('/findroomid',journeycontroller.findroomid);
- router.get('/findjourneys',journeycontroller.findjourneys);
- router.get('/subscribejourney',journeycontroller.subscribejourney);
- router.post('/updatecuststatus',journeycontroller.updatecuststatus);
- router.get('/retrievecuststatus',journeycontroller.retrievecuststatus);

- router.post('/addvn',voicecontroller.addvn);
```
`$.ajax(`
                `{ url: "/vn/addplayedvn", `
                `method: "POST",`
                `data: `
                `{`
                    `username:document.getElementById("username").innerHTML,`
                    `url:url`
                `},`
                `async:false,`
                `success: function(resp) {`
                    `counter=resp;`
                `}`
            `});`
```
- router.post('/listenedtovn',voicecontroller.listened);
- router.get('/retrievelisteners',voicecontroller.retrievelisteners);
