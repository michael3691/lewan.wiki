# 乐玩接口：
## 首页活动列表接口：
* 说明：获取主页所需信息。
* 地址：
* 入参：

| name | type | desc |
| ------------ | ------------- | ------------ |
| lat | double | 纬度 |
| lon | double | 经度 |

* 返回：

```
{
	"code":200,	// 成功
	"msg":"ok",
	"data": 
	[
	    {"id":123,"title":"活动描述","slogan":"活动口号","converUrl":"http://","startTime":12314322313,
              "endTime":3231534543,"poiName":"黄龙","storeCount":10, "isStored":"true"},
	]
}
```

* 说明：获取主页活动分页接口。
* 地址：
* 入参：

| name | type | desc |
| ------------ | ------------- | ------------ |
| startId | long | 上一页最后一个活动的id |

* 返回：

```
{
	"code":200,	// 成功
	"msg":"ok",
	"data": 
	[
	    {"id":123,"title":"活动描述","slogan":"活动口号","converUrl":"http://","startTime":12314322313,
              "endTime":3231534543,"poiName":"黄龙","storeCount":10, "isStored":"true"},
	]
}
```

## 收藏接口：
* 说明：收藏列表接口。
* 地址：
* 入参：

| name | type | desc |
| ------------ | ------------- | ------------ |

* 返回：

```
{
	"code":200,	// 成功
	"msg":"ok",
	"data": 
	[
	    {"id":123,"slogan":"活动口号","thumbnail":"http://","startTime":12314322313,
              "endTime":3231534543,"poiName":"黄龙","storeCount":10},
	]
}
```

* 说明：点击收藏接口。
* 地址：
* 入参：

| name | type | desc |
| ------------ | ------------- | ------------ |
| id | long | 活动id |
| flag | boolean | true:收藏  false:取消收藏 |

* 返回：

```
{
	"code":200,	// 成功
	"msg":"ok"
	"data": 
	[
	    {},
	]
}
```

## 活动详情接口：
* 说明：活动详情接口。
* 地址：
* 入参：

| name | type | desc |
| ------------ | ------------- | ------------ |
| id | long | 活动id |
* 返回：

```
{
	"code":200,	// 成功
	"msg":"ok",
	"data": 
	[
	    {"id":123,"title":"活动描述","slogan":"活动口号","content":"内容","coverUrl":"http://","startTime":12314322313,
              "endTime":3231534543,"latitude":32.123124,"longtude":120.234522,"poiName":"黄          龙","storeCount":10,"isStored":true,"content":"内容","pictureUrls":[],"buyCount":23,"cost":"活动最低费用","costUnit":"元/人","costDepict":"","shareCount":123,"phone":18612312412,"tips":"","qa":"小问与小答的第一个问题","like":[],"comment1":3,"comment2":123,"comment3":33,"comment4":12},
	]
}
```

## 专题列表接口
* 说明：专题首页展示的。
* 地址：
* 入参：

| name | type | desc |
| ------------ | ------------- | ------------ |

* 返回：

```
{
	"code":200,	// 成功
	"msg":"ok",
	"data": 
	[
	    {"id":123,"coverUrl":"http://","content":"内容","flag","标识是活动专题，还是文章","createTime":123123124},
	]
}
```
## 评论接口
* 说明：用户点击4个评论的其中一个。
* 地址：
* 入参：

| name | type | desc |
| ------------ | ------------- | ------------ |
| id | long | 活动id |
| commentId | long | 评论的id，代表点击了4个评论里的其中一个 |

* 返回：

```
{
	"code":200,	// 成功
	"msg":"ok",
	"data": 
	[
	    {},
	]

}
```

## 专题活动集接口
* 说明：根据专题id获得一系列活动。
* 地址：
* 入参：

| name | type | desc |
| ------------ | ------------- | ------------ |
| id | long | 专题id |

* 返回：

```
{
	"code":200,	// 成功
	"msg":"ok",
	"data": 
	[
	    {"id":123,"slogan":"活动口号","thumbnail":"http://","startTime":12314322313,
              "endTime":3231534543,"poiName":"黄龙","storeCount":10},
	]
}
```

## 专题详情接口
* 说明：文章详情。
* 地址：
* 入参：

| name | type | desc |
| ------------ | ------------- | ------------ |
| id | long | 专题id |
* 返回：

```
{
	"code":200,	// 成功
	"msg":"ok",
	"data": 
	[
	    {"id":id,"pictureUrls":[],"content":"内容","isLoved":true, "lovedCount":123, "auther":"小美"},
	]
}
```

## 专题接口
* 说明：文章点赞接口。
* 地址：
* 入参：

| name | type | desc |
| ------------ | ------------- | ------------ |
| id | long | 专题id |
| love | boolean | true:点赞  false:取消点赞 |
* 返回：

```
{
	"code":200,	// 成功
	"msg":"ok",
	"data": 
	[
	    {},
	]
}
```

## 我要纠错接口：
* 说明：获取当前活动坐标，弹出文本框，输入纠错内容。
* 地址：
* 入参：* 

| name | type | desc |
| ------------ | ------------- | ------------- |
| id | long | 活动id |
| content | string | 错误信息 |

* 返回：

```
{
	"code":200,	// 成功
	"msg":"ok"，
	"data": 
	[
	    {},
	]
}
```

## 小问小答列表接口：
* 说明：展示小问小答。
* 地址：
* 入参： 

| name   | type   | desc       |
| -------| -------| ---------- |
| id |  long  | 活动id | 

* 返回：

```
{
	"code":200,	// 成功
	"msg":"ok",
        "data":
        [
          {"question":"123","answer":""},
        ]
}
```

## 小问小答的有用接口：
* 说明：增加左上角有用的数量。
* 地址：
* 入参：* 

| name   | type   | desc       |
| -------| ------- | ---------- |
| id |  long  | 活动id | 

* 返回：

```
{
	"code":200,	// 成功
	"msg":"ok",
	"data": 
	[
	    {},
	]
}
```

## 获取热门词汇：
* 说明：进入搜索主页，展现的热门词汇。
* 地址：
* 入参：

* 返回：

```
{
	"code":200,	// 成功
	"msg":"ok",
        "data": 
	[
            {"key":"asdf"},
	]
}
```

## 搜索接口：
* 说明：根据关键字搜索。
* 地址：
* 入参：

| name             | type               | desc                     |
| -----------------|--------------------| ------------------------ | 
| key    | String | 活动关键字  |

* 返回：

```
{
	"code":200,	// 成功
	"msg":"ok",
	"data": 
	[
	    {"id":123,"slogan":"活动口号","thumbnail":"http://","startTime":12314322313,
              "endTime":3231534543,"poiName":"黄龙","storeCount":10},
	]
}
```