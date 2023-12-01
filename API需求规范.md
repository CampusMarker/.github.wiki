## 域名

假如我们的域名为campusmarker.com(目前这个域名和同名的.cn域名都还没有被注册)
则api地址api.campusmarker.com
标明API的版本,比如api.campusmarker.com/v1/

## 路径与资源

每个网址代表一种资源，所以网址中不能有动词，只能有名词，所用的名词与数据库的表格名对应, 使用复数。
比如，对于商户、评论、用户的资源，采用
https://api.example.com/v1/places
https://api.example.com/v1/users
https://api.example.com/v1/comments

### 单例和集合资源
资源可以是单例或集合。

例如，“users”是一个集合资源，“user”是一个单例资源。

我们可以使用URI“/users”来识别“users”集合资源，使用URI“/users/{userId}”来识别单个“user”资源。

```
/users			//是一个集合资源

/users/{id}		//是一个单例资源
```

### 集合和子集合资源
资源也可能包含子集合资源。

例如，在银行领域，可以使用/users/{userId}/comments”来识别特定“user”的子集合资源“comments”。
同样，可以使用以下方式识别子集合资源“s”中的单例资源“account”：“/users/{userId}/comments/{commentId}”。

> 我们的系统中，comments同时也应该是places的子集合资源



```
/users						//是一个集合资源

/users/{id}/comments		//是一个子集合资源
```


## 请求

对于资源的具体操作类型，由HTTP动词表示，采用restful风格的请求

常用的HTTP动词有下面五个（括号里是对应的SQL命令）。

* GET（SELECT）：从服务器取出资源（一项或多项）。
* POST（CREATE）：在服务器新建一个资源。
* PUT（UPDATE）：在服务器更新资源（客户端提供改变后的完整资源）。
* PATCH（UPDATE）：在服务器更新资源（客户端提供改变的属性）。
* DELETE（DELETE）：从服务器删除资源。

具体来说，比如：

* GET /places：列出所有商户
* POST /places：新建一个商户
* GET /places/ID：获取某个指定商户的信息
* PUT /places/ID：更新某个指定商户的信息（提供该商户的全部信息）
* PATCH /places/ID：更新某个指定商户的信息（提供该商户的部分信息）
* DELETE /places/ID：删除某个商户
* GET /places/ID/comments：列出某个指定商户的所有评论
* DELETE /places/ID/comments/ID：删除某个指定商户的指定评论

## 过滤信息（Filtering）

?limit=10：指定返回记录的数量
?offset=10：指定返回记录的开始位置。
?page=2&per_page=100：指定第几页，以及每页的记录数。
?sortby=name&order=asc：指定返回结果按照哪个属性排序，以及排序顺序。
?comment_type_id=1：指定筛选条件
参数的设计允许存在冗余，即允许API路径和URL参数偶尔有重复。比如，GET /places/ID/comments 与 GET /comments?place_id=ID 的含义是相同的。

## 返回状态码
参考这篇文章
https://restfulapi.net/http-status-codes/

## 返回数据规范

### 不要返回纯本文

API 返回的数据格式，不应该是纯文本，而应该是一个 JSON 对象，因为这样才能返回标准的结构化数据。所以，服务器回应的 HTTP 头的Content-Type属性要设为application/json。

客户端请求时，也要明确告诉服务器，可以接受 JSON 格式，即请求的 HTTP 头的ACCEPT属性也要设成application/json。

### 不要包装数据

response 的 body直接就是数据，不要做多余的包装。错误实例：

{"success":true, "data":{"id":1, "name":"周伯通"} }
针对不同操作，服务器向用户返回的结果应该符合以下规范。

* GET    /collection：返回资源对象的列表（数组）
* GET    /collection/resource：返回单个资源对象
* POST   /collection：返回新生成的资源对象
* PUT    /collection/resource：返回完整的资源对象
* PATCH  /collection/resource：返回完整的资源对象
* DELETE /collection/resource：返回一个空文档
### 发生错误时，不要返回 200 状态码

有一种不恰当的做法是，即使发生错误，也返回200状态码，把错误信息放在数据体里面，就像下面这样。

`{"status": "failure", "data": { "error": "Expected at least two items in list."} }`
正确的做法是，状态码反映发生的错误，具体的错误信息放在数据体里面返回。下面是一个例子。

`HTTP/1.1 400 Bad Request`
`Content-Type: application/json`
`{`
  `"error": "Invalid payoad.",`
  `"detail": {`
    `"surname": "This field is required."`
  `}`
`}`