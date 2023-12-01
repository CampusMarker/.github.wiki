### /user/{user_id}/info
* user_id int 用户id
* username string 用户名
* level int 等级
* school_id int 学校id
* show_shool bool 是否显示学校信息

### /user/{user_id}/comments?page={page_num}&per_page={cnt_per_page}
* cnt int 评论总数
* page_num int 第几页
* cnt_per_page int 每页多少个评论
* data comment[] 评论


## schemas
### user
* user_id int 用户id
* username string 用户名
* level int 等级
* school_id int 学校id
* show_shool bool 是否显示学校信息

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

