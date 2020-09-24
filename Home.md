## <a name="top"></a>设备历史数据 

> [查询某设备上传的数据-不分页](#device_data)
> [查询某设备上传的数据-分页](#page_devive_data)
> [查询某型号下所有设备上传的数据](#model_data)

### <a name="device_data"></a>查询某设备上传的数据-不分页

---

**请求方式/method：** GET

**请求地址/url：** https://iot.c.citic/api/dataapi/devices/{deviceId}/datanopaging?sensors=xx,xx&order=DESC&sort=xx&filter=x:y1|y2&query=x:=:y&startTime=yyyy-MM-dd HH: mm :ss&endTime=yyyy-MM-dd HH: mm :ss

**请求头/header：** 

参数|必须|格式|默认值|说明|示例
------|------|-------|-------|------|------
iotSecret|是|无|text|iot认证信息|5c859b7f1cfc45ac


**查询参数/query：**

参数|必须|格式|默认值|说明|示例
------|------|-------|------|------|------
deviceId|是|String|无|设备id|b255d0329f204****22e5adb31177bc5
sensors|否|String|all|返回值中包含传感器值(key)例2:多个传感器值(key1,key2...),默认全部sensor|T1
order|否|String|desc|排序方向|desc
sort|否|String|ts|排序字段|ts
filter|否|String|无|in 查询-参数形式->key1:value0|T1:a
query|否|String|无|定制查询-参数形式->key1:=:value1,key2:like:partValue|T1:>:1
startTime|否|String|时间最小值|yyyy-MM-dd HH : mm : ss|2019-09-16 10：12：13
endTime|否|String|时间最大值|yyyy-MM-dd HH : mm : ss|2019-09-16 10：12：13


**返回结果：**
```
{
	"code": 0,
	"content": {
		"b255d0329f204****22e5adb31177bc5": [{
				"sensor-01": 90,
				"sensor-02": 90,
		  		....
				"ts": "2018-06-28 16:39:46"
			}
			....
		]
	},
	"msg": "查询成功!"
}
```

**返回参数说明：**

参数|必须|说明
------|------|-------
b255d0329f204****22e5adb31177bc5|是|设备id
sensor-01|否|采集点名称
sensor-02|否|采集点名称
ts|是|数据上传时间


---

### <a name="page_devive_data"></a>查询某设备上传的数据-分页

---

**请求方式/method：** GET

**请求地址/url：** https://iot.c.citic/api/dataapi/devices/{deviceId}/data?sensors=xx,xx&order=DESC&sort=xx&filter=x:y1|y2&query=x:=:y&startTime=yyyy-MM-dd HH: mm :ss&endTime=yyyy-MM-dd HH: mm :ss&start=0&limit=10


**查询参数/query：**

参数|必须|格式|默认值|说明|示例
------|------|-------|------|------|------
deviceId|是|String|无|设备id|205397a84999****808bdf88bb6f253c
sensors|否|String|all|返回值中包含传感器值(key)例2:多个传感器值(key1,key2...),默认全部sensor|T1
start|否|Integer|0|起始条数|0
limit|否|Integer|10|每页条数|10
order|否|String|desc|排序方向|desc
sort|否|String|ts|排序字段|ts
filter|否|String|无|in 查询-参数形式->key1:value0|T1:a
query|否|String|无|定制查询-参数形式->key1:=:value1,key2:like:partValue|T1:>:2
startTime|否|String|最小时间|格式：yyyy-MM-dd HH : mm : ss|2019-09-16 10：12：13
endTime|否|String|最大时间|格式：yyyy-MM-dd HH : mm : ss|2019-09-16 10：12：13


**返回结果：**
```
{
	"code": 0,
	"content": {
		"205397a84999****808bdf88bb6f253c": [{
			"sensor-01": 8,
			"sensor-02": 57,
			"sensor-03": 71,
			....
			"ts": "2018-06-29 11:43:05"
		}],
		"limit": 10,
		"start": 0,
		"totalPage": 1,
		"totalSize": 1
	},
	"msg": "查询成功!"
}
```

**返回参数说明：**

参数|必须|说明
------|------|-------
205397a84999****808bdf88bb6f253c|是|设备id
sensor-01|否|采集点名称
sensor-02|否|采集点名称
sensor-03|否|采集点名称
ts|是|数据上传时间
limit|是|每页条数
start|是|起始条数
totalPage|是|总页数
totalSize|是|总条数

### <a name="model_data"></a>获取某型号下所有设备上传的数据

---

**请求方式/method：** GET

**请求地址/url：** https://iot.c.citic/api/dataapi/apps/{appId}/groups/{groupId}/models/{modelId}/data?sensors=xx,xx&order=DESC&sort=xx&filter=x:y1|y2&query=x:=:y&startTime=yyyy-MM-dd HH: mm :ss&endTime=yyyy-MM-dd HH: mm :ss

**请求头/header：** 

参数|必须|格式|默认值|说明|示例
------|------|-------|-------|------|------
iotSecret|是|无|text|iot认证信息|5c859b7f1cfc45ac


**查询参数/query：**

参数|必须|格式|默认值|说明|示例
------|------|-------|------|------|------
appId|是|String|无|应用id|6puId
groupId|是|String|无|团队id|265
modelId|是|String|无|型号id|22e5adb31177bc5
sensors|否|String|all|返回值中包含传感器值(key)例2:多个传感器值(key1,key2...),默认全部sensor|T1
order|否|String|desc|排序方向|desc
sort|否|String|ts|排序字段|ts
filter|否|String|无|in 查询-参数形式->key1:value0|T1:a
query|否|String|无|定制查询-参数形式->key1:=:value1,key2:like:partValue|T1:>:21
startTime|否|String|最小时间|格式：yyyy-MM-dd HH : mm : ss|2019-09-16 10：12：13
endTime|否|String|最大时间|格式：yyyy-MM-dd HH : mm : ss|2019-09-16 10：12：13

**返回结果：**
```
{
	"code": 0,
	"content": {
		"b255d0329f204****22e5adb31177bc5": [{
				"sensor-01": 90,
				"sensor-02": 90,
		  		....
				"ts": "2018-06-28 16:39:46"
			}
			....
		],
		"205397a84999****808bdf88bb6f253c": [{
				"sensor-01": 90,
				"sensor-02": 90,
		  		....
				"ts": "2018-06-28 16:39:46"
			}
			....
		]
	  	....
	},
	"msg": "查询成功!"
}
```

**返回参数说明：**

参数|必须|说明
------|------|-------
b255d0329f204****22e5adb31177bc5|是|设备id
sensor-01|否|采集点名称
sensor-02|否|采集点名称
ts|是|数据上传时间


---


[![返回顶部](../../../../../static/images/top0.png)](#top)
