# Go note

## 1 type
 type creates a new type, so You have to keep the values using the same type, if you use `type IZ int` ,all those values should user `var a IZ`

## 2 const
常量的值必须是能够在编译时就能够确定的
自定义函数均属于未知，无法用于常量的赋值，但内置函数可以使用，如：len()。
常量还可以用作枚举

## 3 函数
在函数块里面，return 之后的语句都不会执行。如果一个函数需要返回值，那么这个函数里面的每一个代码分支（code-path）都要有 return 语句。