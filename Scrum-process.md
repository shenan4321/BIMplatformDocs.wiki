## Sprint Calendar
``不超过三周。下述是默认时间安排，如若不同，可单独发Sprint Calendar给团队成员。``

|          	| 周一                                  	| 周二 	| 周三                                  	| 周四 	| 周五                                                              	|
|----------	|---------------------------------------	|------	|---------------------------------------	|------	|-------------------------------------------------------------------	|
| 第一周   	| [Planning Meeting](#planning-meeting) 	|      	|                                       	|      	| [Knowledge Sharing & Code Review](#knowledge-sharing-code-review) 	|
| 最后一周 	|                                       	|      	| [Grooming Meeting](#grooming-meeting) 	|      	| [Show Case & Retrospective](#show-case-retrospective)             	|

## Daily Meeting
+ 说问题
+ 说变化

## Grooming Meeting
**人员：**Team  
**目标：**确定下个Sprint目标，收集丰富product backlog  
**议程：**
+ 收集汇总新story进入product backlog
+ 将未做评估的story进行评估
+ 分析新story的外部依赖
+ 评审并调整product backlog中的事项优先级
+ 初步讨论确定下个Sprint的目标

**产出：**
+ 为Planning Meeting的进行准备好product backlog

## Planning Meeting
``杜绝有外部依赖的story进入sprint计划列表``  
**人员：**Team  
**目标：**确定本次的sprint backlog，拆解story为任务使其可落地  
**议程：**  
- 回顾上个Sprint的总结，上个sprint问题的解决方案在本次sprint中实施
- Story的确定与评估
 + 计算故事点：上Sprint故事点完成率 * 可用故事点数
 + 从product backlog中，按优先级确定本Sprint backlog
 + 可能重新评估故事点 | 重新拆分故事
 + 确定演示步骤和
 + 确定可接受标准
- Story拆解为Task
 + 确保考虑到工作中所有的细节 : 编码、测试、代码评审、会议、学习新技术、编写文档
 + 将 sprint backlog的story 拆分为相应的任务

> 拆解task的过程中，可能会调整故事点的预估。  
> 如果故事点过多导致该sprint无法完成，可以予以删减；如果过少，可以予以增加，充实sprint的成果。

**产出：**
 + 可以向相关人员（Team内部、外部依赖团队、业务同事(Optional)）发布的Sprint计划

## Show Case & Retrospective
**人员：**Team  
**目标：**展示成果；Thinking, and do better next sprint.  
**议程：**  
+ 开发人员在**测试环境**展示成果
+ Review Sprint Backlog，根据展示情况，关闭或重新打开Story
+ 每个人都写下这个sprint看到的问题与优点
+ 挑选问题集中的三个进行讨论，`轮流发言`，`并得出解决方案`
+ 确定Knowledge Sharing人员

**产出：**自我认知和团队认知。更清楚的看到团队、流程存在的问题，并得出解决方案

## Knowledge Sharing & Code Review
+ 自主自发的原则进行Knowledge Sharing
+ 按照前端、Java、.Net的顺序进行Code Review，至少每两个Sprint进行一次