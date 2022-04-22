More can be reached by https://github.com/navytux/pygolang

#### 语言方面


|          | 类型      | 泛型     |框架                   |平台兼容   |
| -------- | -------- | -------- |--------               |--------  |
| python    | 动态语言 | 是       |成熟，代表django sanic  |不够支持，需要依赖库|
| Golang    | 静态语言 | 否       |成熟，代表gin、beego    |支持，二进制|


#### 协程对比


|          | 关键字      | 通信-同步                     |通信-互斥           | 数据安全         | 调动机制            |
| -------- | --------   | --------                      |--------           | --------        | --------           |
| python   | await/async| 通过生成器(yield),代码顺序实现  |不需要，本身无法并行 | 安全            | 基于epoll通过事件驱动|
| go       | go         | channel或者sync               |channel             | 加锁或者channel | 通过GMP并发模型      |

协程的4种状态

 + Pending
 + Running
 + Done
 + Cacelled


#### 上下文管理
```
python: with funcA()，其中funcA 实现enter 和exit方法，用于管理生命周期
golang: Context，用于传递上下文值和生命周期
type Context interface {
	Deadline() (deadline time.Time, ok bool)
	Done() <-chan struct{}
	Err() error
	Value(key interface{}) interface{}
}

```

#### seampher信号量

#### 