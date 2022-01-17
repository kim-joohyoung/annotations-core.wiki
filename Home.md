Android Activity, Fragment Help Annotaions

# [Installation](https://github.com/kim-joohyoung/annotations-core/wiki/Installation)
[![](https://jitpack.io/v/kim-joohyoung/annotations-core.svg)](https://jitpack.io/#kim-joohyoung/annotations-core)

```gradle
allprojects {
  repositories {
	...
	maven { url 'https://jitpack.io' }
  }
}
```

```gradle
dependencies {
  ksp 'com.github.kim-joohyoung.annotations-core:annotations-compiler:<version>'
  implementation 'com.github.kim-joohyoung.annotations-core:annotations-runtime:<version>'
}
```

# [Activity](https://github.com/kim-joohyoung/annotations-core/wiki/Activity)
* startActivity : **@ActivityBuilder**
* startActivityForResult-style API : **@ActivityLauncher**

# [Fragment](https://github.com/kim-joohyoung/annotations-core/wiki/Fragment)
* Fragment Builder : **@FragmentBuilder**


