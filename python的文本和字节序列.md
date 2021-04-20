Python 3明确区分了人类可读的文本字符串和原始的字节序列。

字符问题

字符串是字符的序列，每个字符都有一个具体的数字形式的码位来标识，而怎样将码位转化为存储的字节需要使用编码方案，这个编码方案有utf8、utf16等等。

```
s = 'café'
print(len(s))
s8 = s.encode('utf8')
print(s8)
print(len(s8))
print(s8.decode('utf8'))
```


