# 六边形的理解
注意:
- 需要重点去理解 solid在六边形中的体现。
- 重点理解使用依赖注入或其它DI技术来配置化领域模型中的具体类。 一般可用spring的java @Bean实现注入。及为什么这样做（扩展，可靠，便于测试TDD）

重点理解此文章
- https://cloud.tencent.com/developer/article/2351099

- aws的六边形： https://docs.aws.amazon.com/zh_cn/prescriptive-guidance/latest/hexagonal-architectures/hexagonal-architectures.pdf


依赖注入（Dependency Injection）是一种设计模式，用于管理对象之间的依赖关系。在六边形架构中，依赖注入被广泛应用，以实现组件之间的松耦合、易替换和易测试。
在依赖注入中，对象不再负责创建自己所依赖的对象，而是通过外部容器（通常是一个依赖注入框架）来注入这些依赖对象。这样做的好处是，对象之间的关系由外部配置而不是在代码中硬编码，使得代码更加灵活、可维护和可测试。