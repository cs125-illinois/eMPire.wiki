# eMPire

eMPire is a Gradle plugin for managing long auto-graded Android assignments like the [CS 125 Machine Project](https://cs125.cs.illinois.edu/info/2019/fall/syllabus/#_not_machine_problems_a_machine_project). It allows parts of the project to be tested in isolation by compiling test suites separately and letting students swap in precompiled components for past segments of the project they did not complete. Its checkpoint selection mechanism integrates well with that of [GradleGrader](https://github.com/cs125-illinois/gradlegrader).

The rest of this wiki is a tutorial you can follow along with to learn how to use eMPire.