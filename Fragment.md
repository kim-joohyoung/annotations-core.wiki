
# EFragment
```kotlin
@EFragment
class FirstFragment : Fragment() {
    @Arg
    var arg1 : String = ""
    @Arg
    var arg2 : String? = null
	...
	override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        injectArgs()
    }
}
```

```kotlin
val fragment = FirstFragmentBuilder("aaa", null).build()
val bundle = FirstFragmentBuilder("aaa", null).bundle()
```

# Fragment with Companion
```kotlin
@EFragment
class FirstFragment : Fragment() {
    @Arg
    var arg1 : String = ""
    @Arg
    var arg2 : String? = null
	...
	override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        injectArgs()
    }
	...
    companion object {

    }
}
```

```kotlin
val fragment = FirstFragment.newInstance("aaa", null)	
```
