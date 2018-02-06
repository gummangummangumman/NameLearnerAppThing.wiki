# Activity tests
**Test class**: quizTest.java

![](https://i.imgur.com/OuI09j8.png)

***


**Test name**: openQuiz

**Pre-condition(s)**: Needs ID for the activity to be displayed

The test should open the correct activity without going through other activities before it

***

**Test name**: scoreIsSameWhenGuessingWrong

**Pre-condition(s)**: Needs score in quiz activity to be initialized as null

After a wrong guess, the score should remain the same number as the initialized integer
***

**Test name**: scoreIncreases

**Pre-condition(s)**: Needs a score activity

A correct guess will take the score activity integer and add one to it
***

**Test name**: ignoresCase

**Pre-condition(s)**: Needs a score activity

The quiz should ignore if the answer is typed in lowercase/uppercase or a mix
***



# Business logic tests
**Test class**: addTest.java

![](https://i.imgur.com/GgoMVYC.png)

***

**Test name**: personsIncreasesSizeWhenAddingPerson

**Pre-condition(s)**: needs a Person array in the class Data.java

The quiz should pass if the person array size increases after adding a new person to it
***

# Summary

Instrumented tests gives the developer freedom in what is possible to test in less time (and code) than a normally planned test would be. Espresso testing makes it easy to write an entire test in one line of code without much setup and initializing in the same test class.

We learned that when trying to set an image resource to an ImageView for testing purposes, the test classes aren't allowed to edit resources this way so everything needs to be run with a matching method from the espresso library.



