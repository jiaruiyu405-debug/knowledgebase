## question

1:goal_swap的task0在r2下，直接code被禁用了，转而vla起手，ds收尾？
这种带扰动的若是训练过得先让code消除扰动后+vla吧，也就是教程中的stage_vla？

现象：r2是（code，vla，gpt）,但是**articulated**没有code
vla也是去抓抽屉把手的时候也是一直在画圈，但是没有判定为stalled,叫给deepseek后也只是反复抖动走完30步预算（ds是微调用的，没有stalled），reason用来特别多token。
再一个原因就是任务太难（**四个模式全军覆没**）/**在拉抽屉上泛化性没有抓放强**。（与goal_swap的task1对比）

