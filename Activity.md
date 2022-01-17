
## @ActivityLauncher
```kotlin
@ActivityLauncher
@Result("result1", String::class)
@Result("result2", String::class)
class SecondActivity : AppCompatActivity() {
    @Extra
    lateinit var arg1 : String
    @Extra
    lateinit var arg2 : String
	...
	override fun onCreate(savedInstanceState: Bundle?) {
		...
		SecondActivityLauncher.inject(this)
		...
        binding.close.setOnClickListener {
            SecondActivityLauncher.setResult(this, RESULT_OK, "Successes", "Successes")
            finish()
        }
	}
}
```

```kotlin
class MainActivity : AppCompatActivity() {
    ...
    private val launcher = SecondActivityLauncher()
    ...
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
	launcher.register(this)
        ...
        binding.fab.setOnClickListener {
            launcher.launch("test", "tes2"){result1, result2 ->
                Toast.makeText(this, "$result1, $result2", Toast.LENGTH_SHORT).show()
            }
        }
    }
}
```

## @ActivityBuilder
```kotlin
@ActivityBuilder
class SecondActivity : AppCompatActivity() {
    @Extra
    lateinit var arg1 : String
    @Extra
    lateinit var arg2 : String
	...
	override fun onCreate(savedInstanceState: Bundle?) {
		...
		SecondActivityBuilder.inject(this)
		...
	}
}
```

```kotlin
val intent = SecondActivityBuilder.intent(this, "aaa", "bbb")
val bundle = SecondActivityBuilder.bundle("aaa", "bbb")
SecondActivityBuilder.startActivity(this, "aaa", "bbb")
````

