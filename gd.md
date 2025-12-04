# 2. GD图形库(include "gdtool")

要使用此部分API，需在Lua业务逻辑中包含如下代码行：

```lua
include "gdtool"
```

## 2.1. newGraphicVerifiCode(opt)

**功能：**

生成图形验证码

**参数：**

| 参数名称 | 父参数(table) | 约束 | 类型 | 描述 |
|----|----|----|----|----|
| opt | | 可选 | table | 图形控制参数 |
| width | opt | 可选 | integer | 图片长度（像素） |
| height | opt | 可选 | integer | 图片高度（像素） |
| nchar | opt | 可选 | integer | 验证码字符个数，缺省4个；可选字符包括字母+数字，共计62个；|

**返回值：**

两个值：code, png
code = 验证码文本，比如`ABCD`
png = 原始图片数据，二进制的

**例子：**

```lua
include "gdtool"

function foo()
	local opt = {
		width = 60, -- 图片长度
		height = 30, -- 图片高度
		nchar = 4 -- 验证码包含字符个数
	}
	local code, png = newGraphicVerifiCode(opt)
	debugf("code=%s, png=%s", code, base64Encode(png))

	-- 保存PNG图片
	local fp = io.open("code.png", "wb")
	fp:write(png)
	fp:close()

	-- base64编码传输
	sendAck({Retn = 200, Desc = "OK"}, {StringCode = code, GraphicCode = base64Encode(png)})
end
```