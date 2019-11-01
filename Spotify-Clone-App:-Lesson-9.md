## Overview

In this lesson, we will learn
* [ExoPlayer 2](https://exoplayer.dev/) Basics
* Creating [MediaSource](https://exoplayer.dev/media-sources.html)
* Live Radio Streaming and Controlling

## We will learn
* Streaming radio using ExoPlayer.
* Changing UI states with player status, dynamically.

## Prepared Resources
```kotlin
//Creates player
ExoPlayerFactory.newSimpleInstance(app.applicationContext)
```
```kotlin
//Create data source factory
DefaultDataSourceFactory(app.applicationContext, getUserAgent())
```
```kotlin
//Creates user agent
Util.getUserAgent(app.applicationContext, "spotifyRadioApp")
```
```kotlin
//Creates media source
ProgressiveMediaSource.Factory(dataSourceFactory).createMediaSource(uri)
```

## Dependencies
```groovy
implementation 'com.google.android.exoplayer:exoplayer:2.10.1'
```

# Source Code

[Branch Lesson 9](https://github.com/Koducation/AndroidCourse101/tree/lesson-9-exoplayer)

# Lesson Video

* **Will be available on [youtube](http://bit.ly/2MwvAUy) soon.**


