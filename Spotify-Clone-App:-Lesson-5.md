## Overview

In this lesson, we will learn
* [Android Architecture Components](https://developer.android.com/jetpack/docs/guide) basics
* [Activity and Fragment lifecycle](https://developer.android.com/guide/components/activities/activity-lifecycle)
* Rotation support using [ViewModel](https://developer.android.com/topic/libraries/architecture/viewmodel)
* Reactive UI using [LiveData](https://developer.android.com/topic/libraries/architecture/livedata)
* Fragment without memory leak

## What is our concern?

Users are generally interrupted by other applications(incoming calls, music player app to skip to the next song, etc.). So Is your app ready for those scenarios? ViewModel and LiveData come to help in these situations. They provide us a way to save loaded data in a LiveData and keep ViewModel instance even if user changes device orientation.

End of this lesson, our app will be lifecycle aware and memory efficient.

## Dependencies

```groovy
implementation "androidx.lifecycle:lifecycle-extensions:2.1.0"
kapt "androidx.lifecycle:lifecycle-compiler:2.1.0"
```

## Source code

[Branch Lesson 5](https://github.com/Koducation/AndroidCourse101/tree/lesson-5-architecture-components) 

## Lesson Video

* **Will be available on [youtube](http://bit.ly/2MwvAUy) soon.**

