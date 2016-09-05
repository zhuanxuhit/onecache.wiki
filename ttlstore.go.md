ttlWatcher函数
```go
    for {
      // Wait for a new key to ttl.
      // wait会自动的unlock，并且挂起当前goroutine
      // 因为第一次调用wait的时候，lock没有锁定，所以需要外部锁定
      //    c.L.Lock() 
      //    for !condition() {
      //        c.Wait()
      //    }
      //    ... make use of condition ...
      //    c.L.Unlock()
      d.c.L.Lock() // 上锁
      for !d.change(key, exp) { // 等待ttl的key改变
        // 等待quit，对于chan，如果close掉了，从chan读取会返回默认值
        // 通过quit chan，将所有的goroutine都退出
      }
      // 如果上一个定时删除的操作还没有结束，则取消 reap 操作
      // Update the next key to ttl.
      // 取得当前heap的顶
      // 执行删除操作，里面就是一个定时器，一个abort
      abort = make(chan bool)
      go d.reap(key, exp, abort)
    }
```
其余都是一些基本的数据操作了，数据的存储采用的基数树
