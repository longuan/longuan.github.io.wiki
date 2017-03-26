## nslookup -q=any baidu.com 8.8.8.8

其中any可以替换为mx，ns，A

## dig baidu.com any 8.8.8.8

any可以替换成mx，ns，A

### dig只显示结果  `dig +noall +answer baidu.com any`

### dig追踪查询过程  `dig +trace www.baidu.com`