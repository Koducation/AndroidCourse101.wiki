## Overview

In this lesson, we will learn
* Inject into Retrofit, OkHttp using Dagger 2
* Inject into ViewModel using Dagger 2
* Applying Dependency Injection everywhere in our app

## We will learn
* Using Injection in Fragments/Activities.
* Constructor injection.
* `Inject` into ViewModels with `ViewModelProvider.Factory`.

## Prepared Sources

We need these codes in our project. You can create by yourself those codes but I added to here for simplicity.
```kotlin
class ViewModelFactory @Inject constructor(private val viewModels: MutableMap<Class<out ViewModel>, Provider<ViewModel>>) :
    ViewModelProvider.Factory {

    override fun <T : ViewModel> create(modelClass: Class<T>): T =
        viewModels[modelClass]?.get() as T
}
```
```kotlin
@Target(AnnotationTarget.FUNCTION, AnnotationTarget.PROPERTY_GETTER, AnnotationTarget.PROPERTY_SETTER)
@kotlin.annotation.Retention(AnnotationRetention.RUNTIME)
@MapKey
internal annotation class ViewModelKey(val value: KClass<out ViewModel>)
```
```kotlin
@Module
abstract class ViewModelModule {

    @Binds
    internal abstract fun bindViewModelFactory(factory: ViewModelFactory): ViewModelProvider.Factory
}
```

# Source Code

[Branch Lesson 8](https://github.com/Koducation/AndroidCourse101/tree/lesson-8-dagger)

# Lesson Video

* **Will be available on [youtube](http://bit.ly/2MwvAUy) soon.**



