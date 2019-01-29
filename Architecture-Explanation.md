### Overview
MVVM architecture is used in this app along with RxJava. There are many different ways to implement MVVM, so this should give a rough idea of it is implemented in this project.

The following drawing shows a rough idea.

<img width="300px" alt="screen shot 2018-11-30 at 17 48 05" src="https://user-images.githubusercontent.com/1988156/49278439-2408e780-f4c8-11e8-90be-51a13ea12c02.png">

`ViewModel` contains all the logic, so that we can run JUnit test on it without touching AndroidTest.

Referring to the image label 1,2,3,4, here's an explanation of it. 

1,2 is the **input** towards `ViewModel`. 3,4 is the **output** of `ViewModel`. In JUnit test, we can supply different combination of 1 and 2, and assert on 3, and 4.

All 1,2,3,4 is defined by a `Contract`. By looking at the `Contract`, you can roughly understand what an activity is doing.

Here's the breakdown of what each of them are:
1. The `input` - any user interaction
2. The `repo` - the data source (can be from database) or network call
3. The `ScreenState` - describe the state of the UI, the things that you want to retain during a screen rotation
4. The `ViewAction` - transient actions in the screen, doesn't need to survive screen rotation, for example: if you need to show a toast message for reporting an error, it should be this, and not 3.

##### RxJava
Asides from being good at manipulating threads, RxJava is very good at redirecting the streams of events. So I've decided to use in in almost every app I made. As an example, 4 different events such as: 

- initial launch
- retrying after connection failure
- loading more
- changing subreddit

All of them trigger the same event, which is **getting more posts from the network**. RxJava can help to merge all this flow into 1 stream of data: [example code](https://github.com/worker8/Pixels/blob/b34b0a5fdf6e5e63f9298ccea51f08afaef792ca/app/src/main/java/beepbeep/pixelsforreddit/home/HomeViewModel.kt#L47)

A few tips for those unfamiliar with RxJava:
- use `doOnNext` instead of `map` when you don't need to mutate the data
- remember to `dispose()` when you don't need the subscription anymore, otherwise use `clear()`
- avoid the use of `subjects` whenever possible (I think I can reduce a few of them...)
  - use RxBinding instead of subject for making views into Rx
  - subjects are used to bridge the gap of Rx and non-Rx api
- for expected errors, don't throw the error but instead, handle it by showing correct retry UI. Because throwing error will will terminate the Rx stream, and it should be the last resort.

##### Modularization
Currently only the network layer is extracted as a separate module. I currently do not have enough knowledge on Reddit Api, but this can potentially become a Reddit Kotlin client in the future, if I gain enough knowledge.

Since the codebase is very small now, I only have network module and main app module. It can be further divided in the future.