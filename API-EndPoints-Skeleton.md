#_**Documentation of API Endpoints Skeleton**_

**Connection Initialization**
```
`var connection = new RTCMultiConnection();`
```
```
`connection.session = {`
    `audio: true,`
    `video: false,`
    `data: true`
 `};`
```

```
 `connection.mediaConstraints = {`
     `audio: true,`
     `video: false,`
     `data: true`
 `};`
```
**Open or joining room**

`connection.openOrJoin(id);`

**When customer/client receives a msg**

`connection.onmessage = function(event) {};`

**Find Room id of a journey**
```
`$.ajax(`
            `{ url: "/journey/findroomid", `
            `method: "GET",`
            `data: {username:username},`
            `async: false,`
            `success: function(resp) {`
            `roomid=resp[0].roomid;`
            `}`
        `});`
```
** Update customer status if he/she rode **
```
` $.ajax(`
            `{ url: "/journey/updatecuststatus", `
            `method: "POST",`
            `data: {username:document.getElementById("username").innerHTML,`
             `roomid:document.getElementById("room").value`
             `},`
            `success: function(resp) {`
            `}`
        `});`
```

**Adding Voice notes**
```
$.ajax(
                { url: "/vn/addvn", 
                method: "POST",
                async:false,
                data: {
                    username:document.getElementById("username").innerHTML,
                    url:url
                },
                success: function(resp) {
                    id=resp;
                }
            });
```

**Get from database voice note ID and insert it to played voicenote table**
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
**Post request if username listened to voicenote**
```
`$.ajax(`
                    `{ url: "/vn/listenedtovn", `
                    `method: "POST",`
                    `data: {`
                        `username:document.getElementById("username").innerHTML,`
                        `id:counter`
                    `},`
                    `success: function(resp) {`
                    `}`
                `});`
```
