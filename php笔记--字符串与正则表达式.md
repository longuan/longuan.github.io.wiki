
## 0x00 前言

分为三个部分：

- 正则表达式
- 字符串管理
- pear的 validate_US包

## 0x01 正则表达式

>PHP 将提供两个 regex 编程接口，一个用于可移植操作系统接口（Portable Operating System Interface，POSIX），另一个接口用于 Perl Compatible Regular Expressions (PCRE)。基本上，推荐使用第二个接口，因为 PCRE 比 POSIX 实现更加强大，可以提供能在 Perl 中找到的所有操作符。



#### 1.1 正则表达式语法（perl）

![](./images/perl-regex.png)

- 一般是使用斜线 / 作为定界符
- 修饰符
    + i 大小写不敏感
    + g 查找所有的匹配
    + m 多行模式
    + s 单行模式，忽略一个字符串的所有换行符，作用与m正好相反
    + x 忽略表达式中的空白和注释
    + U 和问号的作用差不多，非贪婪匹配
    + e
- 元字符
    + \A
    + \b 匹配单词边界
    + \s 匹配空白字符
    + \b 匹配数字
    + \w 相当与[a-zA-Z0-9_]
    + .匹配除换行外的任何字符


#### 1.2 正则表达式函数（perl）

在PHP中，有两套正则表达式函数库：

- POSIX 扩展的正则表达式函数（ereg_）。
- Perl 兼容的正则表达式函数（preg_）。（推荐）

提供了8个函数

- preg_grep。`array preg_grep ( string $pattern , array $input [,int $flags = 0])`  
    + flags如果设置为PREG_GREP_INVERT, 这个函数返回输入数组中与 给定模式pattern不匹配的元素组成的数组。
    + 输出数组对应于输入数组的索引顺序。

- preg_match。 `int preg_match ( string $pattern , string $subject [, array &$matches [, int $flags = 0 [, int $offset = 0 ]]] )`
    + preg_match()在第一次匹配后 将会停止搜索
    + 如果提供了参数matches，它将被填充为搜索结果。 $matches[0]将包含完整模式匹配到的文本， $matches[1] 将包含第一个捕获子组匹配到的文本，以此类推。
    + flags可以被设置为以下标记值：PREG_OFFSET_CAPTURE。对于每一个出现的匹配返回时会附加字符串偏移量。会改变填充到matches参数的数组
    + 可选参数 offset 用于 指定从目标字符串的某个位置开始搜索(单位是字节)。

- preg_match_all。 `int preg_match_all ( string $pattern , string $subject [, array &$matches [, int $flags = PREG_PATTERN_ORDER [, int $offset = 0 ]]] )`
    + flag有三种取值PREG_PATTERN_ORDER、PREG_SET_ORDER、PREG_OFFSET_CAPTURE

- preg_quote。`string preg_quote ( string $str [, string $delimiter = NULL ] )`
    + preg_quote()需要参数 str 并向其中 每个正则表达式语法中的字符前增加一个反斜线
    + 正则表达式特殊字符有： `. \ + * ? [ ^ ] $ ( ) { } = ! < > | : -`

- preg_replace。`mixed preg_replace ( mixed $pattern , mixed $replacement , mixed $subject [, int $limit = -1 [, int &$count ]] )`
    + pattern和replacement可以是字符串或者数组，所以其类型是mixed 
    + PHP 5.5.0 起， 传入 "\e" 修饰符的时候，会产生一个 E_DEPRECATED 错误； PHP 7.0.0 起，会产生 E_WARNING 错误，同时 "\e" 也无法起效。请使用preg_replace_callback。

- preg_filter。`mixed preg_filter ( mixed $pattern , mixed $replacement , mixed $subject [, int $limit = -1 [, int &$count ]] )`

- preg_replace_callback。`mixed preg_replace_callback ( mixed $pattern , callable $callback , mixed $subject [, int $limit = -1 [, int &$count ]] )`
    + 这个函数的行为除了 可以指定一个 callback 替代 replacement 进行替换 字符串的计算，其他方面等同于 preg_replace()。

- preg_split。`array preg_split ( string $pattern , string $subject [, int $limit = -1 [, int $flags = 0 ]] )`。通过一个正则表达式分隔给定字符串.
    + flags可以取值PREG_SPLIT_NO_EMPTY、PREG_SPLIT_DELIM_CAPTURE、PREG_SPLIT_OFFSET_CAPTURE

- preg_replace_callback_array  （php7）


## 0x02 字符串函数

#### 2.0 内容简介

- 确定字符串长度
    + int strlen(str)
- 比较字符串
    + int strcmp(str1,str2) 区分大小写，返回值与 $str1 == $str2 不同
    + int strcasecmp(str1,str2) 不区分大小写
    + int strspn(string,charlist,start,length) 
- 处理字符串大小写
    + string strtolower(str)
    + string strtoupper(str)
    + string ucfirst(str) 将字符串第一个字符变成大写
    + string ucwords(str) 将字符串每个单词的第一个字母变成大写
- 字符串与HTML之间的相互转换
    + string nl2br(str) 将换行符转换为`<br/>`
    + string htmlentities ( string $string [, int $flags = ENT_COMPAT | ENT_HTML401 [, string $encoding = ini_get("default_charset") [, bool $double_encode = true ]]] )
    + htmlspecialchars函数只转换`& ' " < >`，而htmlentities会转换所有
    + string strtr(str,array) 自定义转换映射
    + string strip_tags(str,allow_tags)
- 其他正则表达式函数
    + array explode(sep,str,limit)  
    + string implode(del,array)
    + int strops(str,substr,offset) 找到substr在str中第一次出现的位置。strrpos()
    + `mixed str_replace ( mixed $search , mixed $replace , mixed $subject [, int &$count ] )`
    + `string strstr ( string $haystack , mixed $needle [, bool $before_needle = false ] )`返回 haystack 字符串从 needle 第一次出现的位置开始到 haystack结尾的字符串
    + `string substr ( string $string , int $start [, int $length ] )`
    + substr_count()返回一个字符串在另一个字符串中出现的次数
    + substr_replace() 将字符串的一部分用另一个字符串替换
- 填充和剔除字符串
    + string ltrim(str, charlist)
    + string rtrim(str, charlist)
    + string trim(str, charlist)
    + string str_pad(str,len,pad_str, pad_type)
- 统计字符和单词个数
    + count_chars() 返回各个字符的出现次数
    + str_word_count() 返回字符串的单词总数



[php字符串官方文档](http://php.net/manual/zh/book.strings.php)
