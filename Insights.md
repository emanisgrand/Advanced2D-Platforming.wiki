The duck script will take advantage of the fact that it's before Walk, Jump, and LongJump, and, in this case, its `Disable Scripts` function will disable the other scripts before they even have a chance to execute. This way we don't run into any race conditions where one script executes before the other gets to finish.

![image](https://user-images.githubusercontent.com/11033188/60855332-433fc400-a1d1-11e9-9ec0-a818ba0e953f.png)
