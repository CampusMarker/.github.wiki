> 所有需要管理员才能修改的字段加粗表示

> 以下所有API均需要在HTTP头添加token信息：`key：Authorization, value：Bearer {Token}`

## USER
### /user/{user_id} —— PATCH
* username string 用户名
* **level int 等级**
* **school_id int 学校id**
* show_shool bool 是否显示学校信息
* register_date string 注册日期
* certificated bool 是否已认证

## schemas
### user
* user_id int 用户id
* username string 用户名
* level int 等级
* school_id int 学校id
* show_shool bool 是否显示学校信息
* register_date string 注册日期
* certificated bool 是否已认证

### comment
* comment_id int 评论id
* place_id int 商家id
* user_id int 发表此评论的用户
* rate int(1-5) 评分
* text string 评论文本
* pictures string[] 图片列表
* like int 赞同数
* dislike int 反对数
* date string 日期
* cost float 人均消费

### place
* place_id int 商户信息
* place_name string 商户名
* avg_rate int 平均评分
* avg_cost float 平均消费
* address string 地点
* tag tag[] 标签

### tag
* tag_id int tag id
* name string 名字
* type int 类型

### pagination
* cnt int 总数
* page_num int 第几页
* cnt_per_page int 每页多少个