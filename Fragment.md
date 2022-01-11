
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
        FirstFragmentBuilder.inject(this)
    }
}
```

```kotlin
val fragment = FirstFragmentBuilder.build("aaa", null)
val bundle = FirstFragmentBuilder.bundle("aaa", null)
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
            FirstFragmentBuilder.inject(this)
    }
    ...
    companion object {

    }
}
```

```kotlin
val fragment = FirstFragment.newInstance("aaa", null)	
```
