## 启动一个DialogFragment

```kotlin
val requestKey = request(TestDialog2::class.java)
requestKey.observe(TestDialog2.Result::class.java) {
}
```

## 使用navigation 打开的Fragment

```kotlin
val requestKey = findNavController().request(R.id.action_FirstFragment_to_testDialog)
requestKey.observe(NavigationDialog.Result::class.java) {
}
```

前面的需要开启**context-receiver**，当然这个只需要在build.gradle.kts 中设置

```kts
setupPreviewFeature()
```

就好。

或者可以使用

```kotlin
val requestKey = request(TestDialog2::class.java)
observeResponse(requestKey, TestDialog2.Result::class.java) {
}
```

```kotlin
val requestKey = findNavController().request(R.id.action_FirstFragment_to_testDialog)
observeResponse(requestKey, NavigationDialog.Result::class.java) {
}
```

## 使用Action 打开Fragment

借助action 就需要记住对应的navigationId，调用链更加清晰。

```kotlin
findNavController().request(R.id.action_FirstFragment_to_SecondFragment)
```

或者使用生成的NavDirections（需要跳转的Fragment 需要带有参数才会生成）。

```kotlin
findNavController().request(NavigationInvokeFragmentDirections.actionFirstFragmentToSecondFragment())
```

或者开启了previewFeature

```kotlin
NavigationInvokeFragmentDirections.actionFirstFragmentToSecondFragment().request()
```
