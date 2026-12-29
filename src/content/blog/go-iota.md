---
title: Go 语言基础：iota
date: '2026-12-29'
link: go-iota
description: 用常量声明示例说明 iota 如何计数、跳过值和定义存储单位。
categories: [编程笔记]
tags: [Go]
---

## iota
**iota**是go语言的常量计数器，只能在常量表达式中使用

**iota**在const关键字出现时将被重置为0.const中每新增一行常量声明将是iota计数一次
（iota可理解为const语句块中的索引）。使用iota可以简化定义，在定义枚举时有用。

举个例子
```
const (
		n1 = iota //0
		n2        //1
		n3        //2
		n4        //3
	)
```

#### 几个常见iota示例
##### 使用_跳过某些值
```
const (
		n1 = iota //0
		n2        //1
		_
		n4        //3
	)
```
##### `iota`声明中间插队
```go
const (
		n1 = iota //0
		n2 = 100  //100
		n3 = iota //2
		n4        //3
	)
	const n5 = iota //0
```
##### 定义数量级 （这里的`<<`表示左移操作，`1<<10`表示将1的二进制表示向左移10位，也就是由`1`变成了`10000000000`，也就是十进制的1024。同理`2<<2`表示将2的二进制表示向左移2位，也就是由`10`变成了`1000`，也就是十进制的8。）
```
const (
		_  = iota
		KB = 1 << (10 * iota)
		MB = 1 << (10 * iota)
		GB = 1 << (10 * iota)
		TB = 1 << (10 * iota)
		PB = 1 << (10 * iota)
	)
```
##### 多个`iota`定义在一行

```go
const (
		a, b = iota + 1, iota + 2 //1,2
		c, d                      //2,3
		e, f                      //3,4
	)
```
