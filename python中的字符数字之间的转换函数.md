（1）int(x [,base ])         将x转换为一个整数，这里注意啦，如果是小数（浮点数的字符转换，会报错，因为此时此刻需要使用的是float），例如：BMI计算里的身高和体重，height = input('请输入身高，单位m:')
weight = input('请输入体重，单位kg:')
height =float(height)
weight =float(weight)
bmi=weight/(height*height)
if bmi<18.5:
    print('过轻')
elif bmi<=25:
    print('正常')
elif bmi<=32:
    print('肥胖')
else:
    print('严重肥胖'),
> 请输入身高，单位m:1.83
> 请输入体重，单位kg:89
> Traceback (most recent call last):
>   File "E:/编程学习/python/练习/BMI计算.py", line 4, in <module>
>     height =int(height)
> ValueError: invalid literal for int() with base 10: '1.83'
> ***

（2）long(x [,base ])        将x转换为一个长整数    
float(x )               将x转换到一个浮点数    
complex(real [,imag ])  创建一个复数    
str(x )                 将对象 x 转换为字符串    
repr(x )                将对象 x 转换为表达式字符串    
eval(str )              用来计算在字符串中的有效Python表达式,并返回一个对象    
tuple(s )               将序列 s 转换为一个元组    
list(s )                将序列 s 转换为一个列表    
chr(x )                 将一个整数转换为一个字符    
unichr(x )              将一个整数转换为Unicode字符    
ord(x )                 将一个字符转换为它的整数值    
hex(x )                 将一个整数转换为一个十六进制字符串    
oct(x )                 将一个整数转换为一个八进制字符串   