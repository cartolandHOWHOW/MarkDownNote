```swift
// Swift 程式碼
```
swift ui async
.onAppear{
    Task{
        await doSomething()
    }
}

或是

.task{
    await doSomething()
}

畫面出現在 渲染的view結構之前 所執行的動作