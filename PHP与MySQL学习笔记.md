- include与require的两点区别：
    + require无论如何都会包含，即使if判断不成立
    + require() 函数出错脚本将停止运行，include出错继续运行

- php查询MySQL
    + mysql_fetch_array(data,array_type) array_type默认为both
        * MYSQL_ASSOC - 关联数组
        * MYSQL_NUM - 数字数组
        * MYSQL_BOTH - 默认。同时产生关联和数字数组
    + mysql_fetch_row(data) 从结果集中取得一行作为数字数组。
    + mysql_fetch_assoc(data)  从结果集中取得一行作为关联数组。