Welcome to the 201-principles-translation wiki!
1. Make it Work is more important than make it faster
   让程序稳定工作，在这之上调优性能是比较容易的，

2. document before coding

3. hand-execute every component

4. Trace Tests to Requirements
    big binary table ： rows： tests column： req ，value： 0 | 1
    能够快速跟踪哪些测试是验证哪些需求的。
    所有的需求是否都被tests所覆盖。
    哪些需求是没有验证过的。
    哪些需求是已经验证过的。

5. Plan Tests long before it is time to test
    制定测试计划需要和软件开发同步进行。软件测试计划制定者需要提前review需求说明文档，判定可测试性，并向PM提供反馈。
    在严格的检测场景中，测试计划应该在需求排期后尽快给出。对于集成测试，测试计划需从需求制定初期就开始review需求文档，需要 
    向软件管理者和设计者提供反馈：1）关于合理的资源分配，保证各组件按正确的顺序产出 2）对设计提出修改建议，使测试能够更容 
    易的进行。
    集成测试需要在初步设计排期完成后尽早开始。
    单元测试：测试计划应该在详细设计后立即启动。

6. Do not test you own software
    软件开发人员从来都不能作为自己开发的软件的主测试者。他们可以做一些初期的测试和debug工作。独立测试人员是必须的：
    1） 能够保证在系统基础测试前充分测试
    2） 更好的进行集成测试
    3） 更好的进行软件系统级测试
    软件测试是正确的态度是：更多的曝光出bug。测试是非常困难的如果没有一个好的测试态度的话。

7. do not write your own test plans
    软件开发者本人不应该对自己开发的软件做测试计划，包括测试数据、测试场景等, 因为在做测试计划的时候，可能会犯在软件开发时 
    候的一些错误。比如软件开发时对一个输入参数做了也一个错误的范围假设，在制定软件测试时往往会作出同样的测试假设。如果你的 
    上级要求你写你自己的测试计划的话，建议将这个测试计划的产出工作交给你的工作partner。

8. testing exposes precense of flaws
    软件测试只能用来发现缺陷，但不能证明软件不存在缺陷

9. A sucessful test finds an error
    一个成功的测试是找到一个错误的问题，而不是验证程序工作正常。

10. half the errors found in 15 percent of modules
    保守估计是这个数字。如果在测试软件的时候，如果在一些地方发现了错误，往往你会发现更多。
    在软件项目测试过程中，不仅要记录每次测试发现的bug数，而且要统计每个模块发现的bug总数。如经过历时统计表明一个
    模块很多次的测出问题，那么这个模块你最后从头重写它吧。

11. achieve effective test coverage
    尽管测试并不能证明正确性，但一个彻底的测试依然非常重要。存在一些指标证明软件测试的彻底性
    1）代码覆盖率
    2）逻辑分支覆盖
    3) 执行路径覆盖
    但是要记得： 尽管”有效的“覆盖率比没有覆盖率更好， 但是不要欺骗自己通过一些定义认为程序是正确的。

12. don't integrate before unit-testing
    


