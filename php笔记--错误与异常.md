
## 0x00 前言

这章主要分三个方面介绍php的错误处理

- 配置命令
- 错误日志
- 异常处理

## 0x01 错误行为配置指令

#### 1.1 error_reporting 确定错误报告的级别

```php
<?php

// 关闭所有PHP错误报告,日志中也不会记录
error_reporting(0);

// Report simple running errors
error_reporting(E_ERROR | E_WARNING | E_PARSE);

// 报告 E_NOTICE也挺好 (报告未初始化的变量
// 或者捕获变量名的错误拼写)
error_reporting(E_ERROR | E_WARNING | E_PARSE | E_NOTICE);

// 除了 E_NOTICE，报告其他所有错误
error_reporting(E_ALL ^ E_NOTICE);

// 报告所有 PHP 错误 (参见 changelog)
error_reporting(E_ALL);

// 报告所有 PHP 错误
error_reporting(-1);

// 和 error_reporting(E_ALL); 一样
ini_set('error_reporting', E_ALL);

?>
```

#### 1.2 display_errors 错误回显

启用display_errors 将显示error_reporting所定义的错误内容。应该只在开发阶段启用此选项。

关闭错误回显的同时应当保证启用错误日志，使用 log_errors = On启用错误日志，使用error_log 配置错误日志的文件路径

#### 1.3 其他

- display_startup_errors 显示PHP引擎初始化时遇到的所有错误
- ignore_repeated_errors 忽略重复的错误
- ignore_repeated_source 忽略相同位置发生的错误
- track_errors  在变量$php_errormsg中存储最近发生的错误

## 0x02 错误日志

- error_log指定自定义错误日志文件，保证其可读可写，一般用www-data用户
- 设置error_log为syslog，产生的错误存入操作系统的日志里,unix为syslog,windows为事件event

#### 发送错误消息给syslog

- error_log函数  发送自定义消息
- openlog函数 打开一个与所在平台上系统日志器的连接
- syslog函数 向系统日志发送一条定制消息
- closelog函数 关闭由openlog打开的连接


## 0x3 异常处理

#### 基本异常类

- 默认构造函数  throw new Exception();
- 重载构造函数  throw new Exception("message", 4, $e);
- 扩展异常类 class MyException extends Exception

