### Preface

##### About tokens

There're two kinds of tokens: user token and node token.

The /node/* API calls need node token specified.

##### Authorization method
  * with query string: xxxx/xxxx?access_token=<your token here>
  * with "Authorization" header: Authorization: token <your token here>

##### Post body

Arguments in post body must be specified in application/x-www-form-urlencoded format: arg1=xxx&arg2=xxx, application/json and multipart/form-data are not accepted.

### User management

##### POST /v1/user/create

> curl -d email=aaa@seeedstudio.com -d password=pwd000 https://iot.yuzhe.me/v1/user/create

response:

> {"status": 200, "msg": "User created", "token": "9L0_ofzPHnan91UQbtcCS4KzCI8BGQk6-OgMOtmnI3Q"}

##### POST /v1/user/changepassword

    curl -d password=newpasswd https://iot.yuzhe.me/v1/user/changepassword?access_token=9L0_ofzPHnan91UQbtcCS4KzCI8BGQk6-OgMOtmnI3Q

response:

> {"status": 200, "msg": "User created", "token": "9L0_ofzPHnan91UQbtcCS4KzCI8BGQk6-OgMOtmnI3Q"}