### Overview
MVVM architecture is used in this app along with RxJava. There are many different ways to implement MVVM, so this should give a rough idea of how it works.

This beautiful drawing shows the rough idea.

<img width="300px" alt="screen shot 2018-11-30 at 17 48 05" src="https://user-images.githubusercontent.com/1988156/49278439-2408e780-f4c8-11e8-90be-51a13ea12c02.png">

`ViewModel` contains all the logic, so that we can run JUnit test on it without touching AndroidTest.

Referring to the image label 1,2,3,4, here's an explanation of it. 

1,2 is the input towards `ViewModel`. 3,4 is the output of `ViewModel`. In Junit test, we can supply different combination of 1 and 2, and assert on 3, and 4.

All 1,2,3,4 is defined by a Contract. By looking at a contract, can roughly know what an activity is doing.

Here's the breakdown of what each of them are:
1. The `input` - any user interaction
2. The `repo` - the data source or network call
3. The `ScreenState` - describe the state of the UI, the things that you want to retain during a screen rotation
4. The `ViewAction` - transient actions in the screen, doesn't need to survive screen rotation, for example: if you need to show a toast message for reporting an error, it should be this, and not 3.

