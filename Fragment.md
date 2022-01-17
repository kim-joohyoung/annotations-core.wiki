

## @FragmentBuilder
```kotlin
@FragmentBuilder
class FirstFragment : Fragment() {
    @Arg
    lateinit var arg1 : String
    @Arg
    lateinit var arg2 : String
	...
	override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        FirstFragmentBuilder.inject(this)
    }
}
```

```kotlin
val fragment = FirstFragmentBuilder.build("aaa", "bbb")
val fragment = FirstFragmentBuilder.newInstance("aaa", "bbb")
val bundle = FirstFragmentBuilder.bundle("aaa", null)
```

## @FragmentBuilder with listener
```kotlin
@FragmentBuilder(listener = true)
@Result("result1", String::class)
@Result("result2", String::class)
class SecondFragment : Fragment() {
    @Arg
    var arg1 : String = ""
    @Arg
    var arg2 : String? = null
	...
	override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        SecondFragmentBuilder.inject(this)
    }
	...
    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        ...
        binding.buttonSecond.setOnClickListener {
            SecondFragmentBuilder.setResult(parentFragmentManager, "SecondFragment","Result")
            parentFragmentManager.popBackStack()
        }
    }
}
```

```kotlin
    SecondFragmentBuilder.register(this){result1, result2 ->
        Toast.makeText(context, "==>$result1, $result2", Toast.LENGTH_SHORT).show()
    }
```
