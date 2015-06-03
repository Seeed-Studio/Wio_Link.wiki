### Preface

##### About tokens

There're two kinds of tokens: user token and node token.

The /node/* API calls need node token specified.

##### Authorization method
  * with query string: xxxx/xxxx?access_token=<your token here>
  * with "Authorization" header: Authorization: token <your token here>

##### Post body

Arguments in post body must be specified in application/x-www-form-urlencoded format: arg1=xxx&arg2=xxx, application/json and multipart/form-data are not accepted.

### User management APIs

##### POST /v1/user/create

    curl -d email=aaa@seeedstudio.com -d password=pwd000 https://iot.yuzhe.me/v1/user/create

response:

    {"status": 200, "msg": "User created", "token": "9L0_ofzPHnan91UQbtcCS4KzCI8BGQk6-OgMOtmnI3Q"}

##### POST /v1/user/changepassword

    curl -d password=newpasswd https://iot.yuzhe.me/v1/user/changepassword?access_token=9L0_ofzPHnan91UQbtcCS4KzCI8BGQk6-OgMOtmnI3Q

response:

    {"status": 200, "msg": "User created", "token": "9L0_ofzPHnan91UQbtcCS4KzCI8BGQk6-OgMOtmnI3Q"}

##### POST /v1/user/login

    curl -d email=aaa@aaa.com -d password=aaa https://iot.yuzhe.me/v1/user/login

response:

    {"status": 200, "msg": "Logged in", "token": "aKleqQebIsjmQMSCokemtgNXMD4Y7OTe3uyzEL1iwwA"}

### Nodes management APIs

##### POST /v1/nodes/create

    curl -H "Authorization: token aKleqQebIsjmQMSCokemtgNXMD4Y7OTe3uyzEL1iwwA" -d name=node_1  https://iot.yuzhe.me/v1/nodes/create

response:

    {"status": 200, "msg": "Node created", "node_key": "85a7c2b2fd97c357137414733e65d516", "node_sn": "200d8a94ac5f0905e1fbf9acdfcaba78"}

##### GET /v1/nodes/list

    curl -H "Authorization: token aKleqQebIsjmQMSCokemtgNXMD4Y7OTe3uyzEL1iwwA" https://iot.yuzhe.me/v1/nodes/list

response:

    {"status": 200, "msg": "", "nodes": [{"node_key": "d6d68b4b6b43f213569f5832dd8277b2", "name": "node_1", "node_sn": "f70fd643b73f0c721b007ce453bafddd"}, {"node_key": "85a7c2b2fd97c357137414733e65d516", "name": "node_2", "node_sn": "200d8a94ac5f0905e1fbf9acdfcaba78"}]}

##### POST /v1/nodes/delete

    curl -X POST -H "Authorization: token aKleqQebIsjmQMSCokemtgNXMD4Y7OTe3uyzEL1iwwA" https://iot.yuzhe.me/v1/nodes/delete

response:

    {"status": 200, "msg": "Node deleted"}
