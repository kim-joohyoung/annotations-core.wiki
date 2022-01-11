
# EActivity
```kotlin
@EActivity
class MainActivity : AppCompatActivity() {
    @Extra
    var arg1 : String = ""
    @Extra
    var arg2 : String? = null
	...
	override fun onCreate(savedInstanceState: Bundle?) {
		...
		MainActivityBuilder.inject(this)
	}
}
```

```kotlin

val intent = MainActivityBuilder.intent(this,"aaa", null)
val bundle = MainActivityBuilder.bundle("aaa", null)
MainActivityBuilder.startActivity(this,"aaa", null)
```

# Launcher

```kotlin
@Launcher
class SecondActivity : AppCompatActivity() {

    @Extra
    var arg1 : String = ""
    @Extra
    var arg2 : String? = null

    @ResultExtra
    var result : String? = ""

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        ...
        SecondActivityLauncher.inject(this)
        ...
        button_close.setOnClickListener {
            result = "Successes"
            SecondActivityLauncher.setResult(this, RESULT_OK)
            finish()
        }
    }
}

```

```kotlin
class MainActivity : AppCompatActivity() {
    private val launcher = SecondActivityLauncher()
    ...
    override fun onCreate(savedInstanceState: Bundle?) {
        ...
        launcher.register(this)
        ...
        binding.fab.setOnClickListener {
            launcher.launcher("test", "tes2"){ result ->
                Toast.makeText(this, "$result", Toast.LENGTH_SHORT).show()
            }
        }
    }
```