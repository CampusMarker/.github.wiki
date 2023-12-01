### /user/{user_id}/info
* user_id int 用户id
* username string 用户名
* level int 等级
* school_id int 学校id
* show_shool bool 是否显示学校信息
* register_date string 注册日期
* certificated bool 是否已认证

### /user/{user_id}/comments?page={page_num}&per_page={cnt_per_page}
* pagination pagination 分页信息
* data comment[] 评论

### /place?tags=tag1,tag2,...&page={page_num}&per_page={cnt_per_page}&order_by={order_type}
获取具有以上tag的商家列表
* pagination pagination 分页信息
* data place[] 商家

### /place?search={place_name}&order_by={order_type}
* pagination pagination 分页信息
* data place[] 商家

### /place/{place_id}/info
* place_id int 商户信息
* place_name string 商户名
* avg_rate int 平均评分
* address string 地点
* tag tag[] 标签

### /place/{place_id}/comments?page={page_num}&per_page={cnt_per_page}&order_by={order_type}
* pagination pagination 分页信息
* data comment[] 评论

order_type: {default, date_d, date_a, like_a, like_d, rate_a, rate_d, comment_cnt}

### /tag
* tags tag[] 所有tag

### /tag/{tag_id}
* tag_id int tag id
* name string 名字
* type int 类型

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
* liked_users_id int[]
* disliked_users_id int[]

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
