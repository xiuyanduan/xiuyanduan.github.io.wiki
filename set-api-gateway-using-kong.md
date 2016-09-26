# set api gateway using kong

开源软件[kong](http://getkong.org)可实现api gateway，即作为api网关，转发至后端各api，可以减少后端api认证，访问
次数限制等的开发，减少端口暴露。该软件主要由`Lua`和`nginx`实现，后端数据库连接可选`Cassandra`和`PostgreSQL`

本文环境`kong`连接的为本机的`Cassandra`（注:`kong`版本为`0.9.0`,`Cassandra`版本为`2.2.7`。`kong`目前
仅支持`2.1`,`2.2`版本的`Cassandra`，参见[issue](https://github.com/Mashape/kong/issues/
1524)）

`kong`测试环境搭ip为`10.10.10.52`

启动`kong`后，默认新增两个端口`8000`(用来转发api)`8001`(用来设置)  
以下示例如何将发送到`http://10.10.10.52:8000`的api转发至`http://10.10.10.37`

其中`http`命令为开源软件`httpie`用来发送`HTTP`请求

### [](http://xyduan.com/set-api-gateway-using-kong/#add_api "add api" )add
api

设置命令如下：

`http POST 10.10.10.52:8001/apis name=demo3 request_host=10.10.10.37
upstream_url="http://10.10.10.37"`

测试结果（注:`root:rootSecret`为`10.10.10.37`需要的用户认证）  
`http 10.10.10.52:8000 Host:10.10.10.37 --auth root:rootSecret`

    
    
    HTTP/1.1 200 OK
    
    Allow: GET, HEAD, OPTIONS
    
    Connection: keep-alive
    
    Content-Type: application/json
    
    Date: Thu, 01 Sep 2016 08:29:49 GMT
    
    Server: gunicorn/17.5
    
    Transfer-Encoding: chunked
    
    Vary: Accept, Cookie
    
    Via: kong/0.9.0
    
    X-Frame-Options: SAMEORIGIN
    
    X-Kong-Proxy-Latency: 0
    
    X-Kong-Upstream-Latency: 472
    
    jjkre: hello
    
        "groups": "http://10.10.10.37/groups/",
    
        "reports": "http://10.10.10.37/reports/",
    
        "users": "http://10.10.10.37/users/",
    
        "zpassword": "http://10.10.10.37/zpassword/"  
  
---  
  
### [](http://xyduan.com/set-api-gateway-using-kong/#u589E_u52A0key-
auth_u7528_u6237_u8BA4_u8BC1 "增加key-auth用户认证" )增加key-auth用户认证

1.`http POST 10.10.10.52:8001/apis/demo3/plugins name=key-auth
config.key_names=X-AUTH`

通过插件开启认证

2.`http 10.10.10.52:8000 Host:10.10.10.37 --auth root:rootSecret`

此时通过之前的方法发送请求，会提示未认证

    
    
    HTTP/1.1 401 Unauthorized
    
    Connection: keep-alive
    
    Content-Type: application/json; charset=utf-8
    
    Date: Thu, 01 Sep 2016 08:48:19 GMT
    
    Server: kong/0.9.0
    
    Transfer-Encoding: chunked
    
    WWW-Authenticate: Key realm="kong"
    
        "message": "No API key found in headers or querystring"  
  
---  
  
3.新增consumers, `http POST 10.10.10.52:8001/consumers username=Lily`

4.设置密码, `http POST 10.10.10.52:8001/consumers/Lily/key-auth key=Lily1234`

5.发送api，`http 10.10.10.52:8000 Host:10.10.10.37 X-AUTH:Lily1234 --auth
root:rootSecret`

此时可以正常发送请求，并得到返回值，如下所示：

    
    
    HTTP/1.1 200 OK
    
    Allow: GET, HEAD, OPTIONS
    
    Connection: keep-alive
    
    Content-Type: application/json
    
    Date: Thu, 01 Sep 2016 08:56:25 GMT
    
    Server: gunicorn/17.5
    
    Transfer-Encoding: chunked
    
    Vary: Accept, Cookie
    
    Via: kong/0.9.0
    
    X-Frame-Options: SAMEORIGIN
    
    X-Kong-Proxy-Latency: 0
    
    X-Kong-Upstream-Latency: 335
    
    jjkre: hello
    
        "groups": "http://10.10.10.37/groups/",
    
        "reports": "http://10.10.10.37/reports/",
    
        "users": "http://10.10.10.37/users/",
    
        "zpassword": "http://10.10.10.37/zpassword/"  
  
---  
  
此软件还有其它插件，用以实现各种功能，例如限制api请求次数，写入访问日志等，请查阅[官方文档](https://getkong.org/docs/)
