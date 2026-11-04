https://st8tp3ajl0df3n8b8l8qu.apigateway-cn-beijing.volceapi.com/v1

支持AutomationBench
* 11.12 B030版本发布
* 11.10 就要约测试串讲（约测试只能是周二或周四）
* 11.09 就要完成自验证报告
* 11.06 完成上机验证 + 精度对齐（基本预留3天）
* 11.03 完成代码开发（开发周期，基本是3天）
* 10.30 就要完成软件设计 + 组内串讲。

评审建议：
1. 风险点：评估Docker运行时是否能与官方方式对齐
2. 评估scaffold agent是否能基于terminus-2实现
3. 不在benchmark上实现summarizers，在harbor侧输出归一化
4. 补充详细的用例设计
5. 详设格式参考github上issue格式

https://github.com/ivanbao9783/ivanbao9783.github.io/blob/main/_posts/2026-10-12-automationbench-effort-regression.md
https://claude.dev/blog/spending-your-effort/

## 2026/11/4 测评结果 (可验收)
平均值 59.89pp (60.5pp +-1pp)
测三次 api+100turns+max thinking+max_tokens 64K 
<img width="600" height="200" alt="image" src="https://github.com/user-attachments/assets/2632294e-c55a-4987-8530-95eb31189403" />
<img width="600" height="250" alt="image" src="https://github.com/user-attachments/assets/49d9929f-df2e-4979-9876-48148af1de03" />

## 2026/11/3 测评结果
200turns结果 对比第一次25turns 有明显提升到55.33（+11.2pp） 但对比官方60.5还差~5pp
<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/a206c8d4-76c0-42fe-8325-0401d7972234" />
<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/98761ca9-488c-4eca-be34-b35bdfad6b7c" />

### 失败案例分析
<img width="600" height="500" alt="image" src="https://github.com/user-attachments/assets/93af427a-e67a-4996-8d0d-6066b2ded792" />

### 100turns+384K
<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/fc525059-a940-4957-a6c8-4aeedf17efce" />

### 100turns+384K+max thinking (符合验收标准)
<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/a7e44195-ce55-40f1-b34e-0a063ad88a6d" />
<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/08d14f07-769b-4416-a05e-e55130843d13" />

