FragmentDialog

```kotlin
val requestKey = request(TestDialog2::class.java)
requestKey.observe(TestDialog2.Result::class.java) {
}
```

使用navigation 打开的Fragment

```kotlin
val requestKey = findNavController().request(R.id.action_FirstFragment_to_testDialog)
requestKey.observe(NavigationDialog.Result::class.java) {
}
```