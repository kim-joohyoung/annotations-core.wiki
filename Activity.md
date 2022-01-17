
# @ActivityLauncher 
startActivityForResult-style API
    @ActivityLauncher
    val launcher = SecondActivityLauncher()
    ...
    launcher.register(this)
    ...
    launcher.launch("test", "tes2"){result1, result2 ->
        Toast.makeText(this, "$result1, $result2", Toast.LENGTH_SHORT).show()
    }
```kotlin
