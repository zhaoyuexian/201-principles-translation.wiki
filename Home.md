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
