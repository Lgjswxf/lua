# 7. HTTP服务(include "http")

要使用此部分API，需在Lua业务逻辑中包含如下代码行：

```lua
include "http"
```

## 7.1. http.get(plat, url[, query[[, header], body]])

**功能：**

发起HTTP GET操作请求。

几种用法：

* http.get(plat, url) 缺省，等同query、header、body都为空

* http.get(plat, url, query) 没有HTTP消息体，头域使用plat指定的配置

* http.get(plat, url, query, body) 指定查询参数和HTTP消息体

* http.get(plat, url, query, header, body) 注意头域参数表header位置

**参数：**

| 参数名称 | 父参数(table) | 约束 | 类型 | 描述 |
|----|----|----|----|----|
| plat | | 必选 | string | HTTP服务平台标识，由业务与接口模块约定 |
| url | | 必选 | string | HTTP请求URL，一般为：业务/命令/版本，比如“Corpinter/flow"；URL中若携带了“http://host:port”信息，则优先使用URL中的，否则使用plat对应配置中的HTTP服务器信息； |
| query | | 可选 | table | URL中的查询参数 |
| header | | 可选 | table | HTTP头域参数，最终发出HTTP请求中头域参数为header与plat指定的参数合集 |
| body | | 可选 | table | HTTP消息体，具体参数与命令相关 |

**参数错误：**

类型错误：返回失败；

冗余参数：最多取前5个参数，忽略其它冗余的；

**返回值：**

table类型

| 参数名称 | 父参数(table) | 约束 | 类型   | 描述 |
|----|----|----|----|----|
| Retn | | 必选 | string | 操作结果码，即HTTP状态码 |
| Desc |     | 必选 | string | 操作结果描述，即HTTP状态描述信息 |

**例子：**

```lua
-- 请求命令参数表
local query = {
    transactionId = "16042016042716123512345678901234",
    activityId = 1604,
    partner = "12345678901",
    flow = 1024,
    user = "13812341234",
    openAccount = 1
}
local body = {
    ["appid"] = ""
}
local r = http.get("flow", "Corpinter/flow", query, body)
if r.Retn ~= "200" then
    -- something wrong
    logf("HTTP.GET error: Retn=%s, Desc=%s", r.Retn, r.Desc)
else
    -- OK
end
```

## 7.2. http.post(plat, url[, header, body])

**功能：**

http.post() 发起HTTP **POST**操作请求；

http.put() 发起HTTP **PUT**操作请求；

http.update() 发起HTTP **UPDATE**操作请求；

http.delete() 发起HTTP **DELETE**操作请求；


**参数：**

| 参数名称 | 父参数(table) | 约束 | 类型 | 描述 |
|----|----|----|----|----|
| plat     |               | 必选 | string | HTTP服务平台标识，由业务与接口模块约定 |
| url | | 必选 | string | HTTP请求URL，与对端HTTP服务器约定，比如“http://api.ebopenclound.com/cy/v2/deliverservice”，或者类似“/app/http/sendSms” |
| header | | 可选 | table | 指定HTTP消息头参数，【注意】header和body若有且只有一个，则当做body用；|
| body     |               | 可选 | table/string  | HTTP请求消息体 1).如果body为文本，header需要添加'Content-Type':'application/text', 2).如果需要通过body传文件, header应添加'Content-Type':'application/octet-stream', 且body用base64编码，详见示例. 【注意】header和body若有且只有一个，则当做body用; |

**参数错误：**

类型错误：返回失败；

冗余参数：最多取前4个参数，忽略其它冗余的；

**返回值：**

table类型

| 参数名称 | 父参数(table) | 约束 | 类型 | 描述 |
|----|----|----|----|----|
| Retn |     | 必选 | string                | 操作结果码，即HTTP状态码（200 成功） |
| Desc | | 必选 | string | 操作结果描述，即HTTP状态描述信息 |
| …… | | 可选 | string、number或table | 具体参数依对端的返回结果而定 |

**例子：**

```lua
---- 一个简单例子：为了发送JSON消息,应该如何组织http.post()参数
--[[ 外发的HTTP消息
POST /demo HTTP/1.1
Accept: application/json;charset=UTF-8
Content-Type: application/json;charset=UTF-8
Host: 10.1.62.50:8580
Date: Wed, 16 Nov 2016 09:33:47 GMT
Content-Length: 142

{"appkey":"<passwd>","events":{"abandon":"notify","answer":"notify","trelease":"block"},"usernumber":"+8615112341001"}
--]]

-- "http://host:port"之后部分为HTTP首行中的URL部分
local url = "http://10.1.62.50:8580/demo"
-- 填入HTTP头,"Content-Type"指定HTTP消息体格式,由ISMP接口模块负责转换到合适格式
-- 若不指定"Content-Type",则消息体为ISMP接口模块配置值或缺省JSON格式
-- HTTP头域的"Host"、"Date"、"Content-Length"由ISMP接口模块自动填上
local httpHeader = {
    ["Accept"] = "application/json;charset=UTF-8",
    ["Content-Type"] = "application/json;charset=UTF-8"
}
-- 此部分会转换为指定的格式（JSON/XML/SOAP/URLENCODED）后填入HTTP消息体
local httpBody = {
    ["appkey"] = "<passwd>",
    ["events"] = {
        ["abandon"] = "notify",
        ["answer"] = "notify",
        ["trelease"] = "block"
    },
    ["usernumber"] = "+8615112341001"
}
-- 参数plat（此处值为"Demo"）,对应在ISMP接口模块侧有一组"可选"配置
-- 若url中没有指定"host:port"信息（HTTP服务器）,则从plat指定的配置中获取；
-- plat配置中可以预置一些HTTP头域选项,但是若与httpHeader中选项重复,则使用后者中的；
local url = "/demo"
local r = http.post("Demo", url, httpHeader, httpBody)
if r.Retn ~= "200" then
    logf("HTTP REQ FAILED: %s", r.Desc)
end

--[[ 响应HTTP消息
HTTP/1.1 200 OK
Connection: close
Date: Wed, 16 Nov 2016 12:34:08 GMT
Content-Length: 55

{"Message":{"code":"00000000","description":"Success"}}
--]]
-- 获取应答示例

if r.Message.code ~= "00000000" then
    logf("Failed: %s", r.Message.description)
end

---- 发送XML请求消息示例
--[[ 外发XML消息
POST /demo HTTP/1.1
Content-Type: application/xml;charset=UTF-8
Host: 10.1.62.50:8580
Date: Wed, 16 Nov 2016 11:52:41 GMT
Content-Length: 247

<Request>
    <appkey><passwd></appkey>
    <events>
        <abandon>notify</abandon>
        <answer>notify</answer>
        <trelease>block</trelease>
    </events>
    <usernumber>+8615112341001</usernumber>
</Request>
--]]

local url = "http://10.1.62.50:8580/demo"
-- 指定消息体类型为XML
local httpHeader = {
    ["Content-Type"] = "application/xml;charset=UTF-8"
}
-- httpBody为table,且只有一个元素Request,即XML根结点
local httpBody = {
    Request = {
        ["appkey"] = "<passwd>",
        ["events"] = {
            ["abandon"] = "notify",
            ["answer"] = "notify",
            ["trelease"] = "block"
        },
        ["usernumber"] = "+8615112341001"
    }
}
local r = http.post("Demo", url, httpHeader, httpBody)
if r.Retn ~= "200" then
    logf("HTTP REQ FAILED: %s", r.Desc)
end

--[[ HTTP响应消息
HTTP/1.1 200 OK
Connection: close
Date: Wed, 16 Nov 2016 12:34:32 GMT
Content-Length: 86

<Message>
    <code>00000000</code>
    <description>Success</description>
</Message>
--]]
-- 处理响应
if r.Message.code ~= "00000000" then
    logf("Failed: %s", r.Message.description)
end
```

```lua
function test(argts)
    local url = "http://127.0.0.1:54411/test"
    local plat = "demo"
    local httpHeader = {
        ["Accept"] = "application/json;charset=UTF-8",
	["Content-Type"] = "application/json;charset=UTF-8"
    }
    local httpBody = {
	["ping"] = "xxxxx"
    }
    local ping = "xxxxx"
    
    -- 支持下面5种形式的调用
    local r = http.post(url, plat)
    local r = http.post(url, plat, ping)
    local r = http.post(url, plat, httpBody)
    local r = http.post(url, plat, httpHeader, ping)
    local r = http.post(url, plat, httpHeader, httpBody)

    if r.Retn == "200" then 
        infof("successed to post: %s", r.Desc)
    else
    	infof("failed to post: %s", r.Desc)
    end
end

--  上传放音文件
local wav_file = io.open("sounds.wav", "r")
local wav_content = wav_file:read("a")
local r, err = http.post("sme", "http://target.host.com/", {"Content-Type": "application/octet-stream"}, base64Encode(wav_content))

-- 消息体为密钥等文本
local key = [[<passwd>]]
local r, err = http.post("sme", "http://target.host.com/", {"Content-Type": "application/text"}, key)

```

**支持XML数组、属性、SOAP,请参考"HTTP消息体"**


## 7.3. http.urlEncode/urlDecode(url)

**功能：**

对URL串进行百分号编码/解码。

**参数：**

| 参数名称 | 父参数(table) | 约束 | 类型   | 描述 |
|----|----|----|----|----|
| url | | 必选 | string | URL串，通常不需要对URL进行百分号编解码操作；当URL串中包含汉字等字符时，需对（UTF8编码的）URL串进行百分号编码。 |

**参数错误：**

类型错误：返回原URL串；

冗余参数：最多取前1个参数，忽略其它冗余的；

**返回值：**

string类型，百分号编解码后的URL串；

**例子：**

```lua
-- 请求命令参数表
local url = "http://doc.ebupt.net/论文"
local encodedUrl = http.urlEncode(gb_utf8(url)) -- 此段Lua代码文本为GBK编码
local encodedUrl = http.urlEncode(url) -- 此段Lua代码文本为UTF8编码
logf("%s", encodedUrl) -- http://doc.ebupt.net/%E8%AE%BA%E6%96%87
```


## 7.4. http.download(plat, url[, header[, body]][, path])

**功能：**

依据url下载文件到本地。

几种用法（可选参数的个数和顺序决定着参数含义与作用）：

1. http.download(plat, url) 缺省，不用设置HTTP头域参数、无消息体

2. http.download(plat, url, path) 设置了下载文件本地存储路径

3. http.download(plat, url, header) 设置了HTTP头域参数、无消息体

4. http.download(plat, url, header, path) 设置HTTP头域参数以及本地存储路径

5. http.download(plat, url, header, body) 设置HTTP头域参数以及消息体

6. http.download(plat, url, header, body, path) 设置HTTP头域参数、消息体以及本地路径

**参数：**

| 参数名称 | 父参数(table) | 约束 | 类型   | 描述 |
|----|----|----|----|----|
| plat | | 必选 | string | HTTP服务平台标识，由业务与接口模块约定 |
| url      |               | 必选 | string | URL一般为：{host}/{version}/{product}/downivrfile/{filename}，比如“/v1/scep/downivrfile/notify.mp3"；URL中若携带了“http://host:port”信息，则优先使用URL中的，否则使用plat对应配置中的HTTP服务器信息  |
| header | | 可选 | table | 设置请求头部，当不需要设置header可以省去（**不设置body的前提下**）或者传入空table |
| body | | 可选 | table | HTTP报文body部分，不需要设置时可以省去 |
| path     |               | 可选 | string | path为文件的绝对路径（HTTP接口主机上），此文件若不存在，则新建此文件；此文件若存在，则将会删除存在的文件后重新新建；path支持环境变量以及格式化字符串；API的这种调用注意HTTP接口要和SDC在同一台机器上，否则业务无法再次访问下载的文件； |

1.  若path不存在则文件内容base64编码放在消息中以FileDataBase64字段传递给业务；

**参数错误：**

类型错误：返回失败；

**返回值：**

table类型

| 参数名称 | 父参数(table) | 约束 | 类型 | 描述 |
|----|----|----|----|----|
| Retn           |               | 必选 | string | 操作结果码为三位长度的HTTP状态码或四位长度的内部错误代码，各返回码含义如下： 三位长度的HTTP状态码： 200 **执行成功** 404 资源未找到 406 资源无法访问 …… 四位长度的内部错误代码： 1001 参数错误 1002 格式化错误 1998 发送消息至总线失败 |
| Desc | | 必选 | string | 操作结果描述 |
| FileDataBase64 | | 可选 | string | 当参数path不存在时，文件内容以base64编码返回给业务，**此时文件下载的大小不超过16M** |

**例子：**

```lua

local url = "http://10.137.73.227:1302/v1/scep/downivrfile/notify.mp3"
local header = {
    ["Accept"] = "application/json",
    ["Content-Type"] = "application/json;charset=utf-8",
    ["Authorization"] = "Basic QWxhZGRpbjpvcGVuIHNlc2FtZQ=="
}
local body = {
    ["sepid"] = "433b22d3-b39f-4770-abe3-f35a4b6807f6"
}

-- 将文件下载到指定的路径中（HTTP接口所在的主机）,API的这种调用注意HTTP接口
-- 要和业务在同一台机器上,否则业务无法再次访问下载的文件
local filepath = "$HOME/destFile"
local r = http.download("DEMO", url, header, body, filepath)
--local r = http.download("DEMO", url, header, filepath)
--local r = http.download("DEMO", url, filepath)
if (r.Retn == "200") then
    logf("文件下载成功")
else
    logf("文件下载失败")
end

--在消息中以base64编码携带消息内容
local r = http.download("DEMO", url, header, body)
--local r = http.download("DEMO", url, header)
--local r = http.download("DEMO", url)
if (r.Retn == "200") then
    local filebase64 = r.FileDataBase64
    --获取文件的内容可以用base64Decode(str)解码
    --local filedata = base64Decode(filebase64)
    logf("文件下载成功,文件base64编码为：%s", filebase64)
else
    logf("文件下载失败")
end
```