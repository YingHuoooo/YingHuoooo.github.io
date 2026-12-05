---
title: "JVM中的Classloader"
date: 2019-07-13 09:36:35
updated: 2019-07-13 09:47:03
tags:
  - "JVM"
---

一个JVM中默认的classloader有Bootstrap ClassLoader、Extension ClassLoader、App ClassLoader，分别各司其职：

<!-- more -->

-   **Bootstrap ClassLoader** 负责加载java基础类，主要是 %JRE\_HOME/lib/ 目录下的rt.jar，resources.jar，charsets.jar和class等
-   **Extension ClassLoader** 负责加载java扩展类，主要是 %JRE\_HOME/lib/ext 目录下的jar和class
-   **App ClassLoader**负责加载当前java应用的classpath中的所有类。

classloader 加载类用的是全盘负责委托机制。

所谓全盘负责，即是当一个classloader加载一个Class的时候，这个Class所依赖的和引用的所有 Class也由这个classloader负责载入，除非是显式的使用另外一个classloader载入。

所以，当我们自定义的classloader加载成功了com.company.MyClass以后，MyClass里所有依赖的class都由这个classLoader来加载完成。

比较两个类是否相等，只有这两个类是由同一个类加载器加载才有意义。否则，即使这两个类是来源于同一个Class文件，只要加载它们的类加载器不同，那么这两个类必定不相等。

​ <strong>1.什么是类加载器？</strong>

​ 把类加载的过程放到Java虚拟机外部去实现，让应用程序决定如何去获取所需要的类。实现这个动作的代码模块称为“类加载器”。

​ **2.有哪些类加载器，分别加载哪些类**

​ 类加载器按照层次，从顶层到底层，分为以下三种：  
(1)启动类加载器 : 它用来加载 Java 的核心库，比如String、System这些类

​ (2)扩展类加载器 : 它用来加载 Java 的扩展库。

​ (3) 应用程序类加载器 : 负责加载用户类路径上所指定的类库，一般来说，Java 应用的类都是由它来完成加载的。

​ **3.双亲委派模型**

​ 我们应用程序都是由以上三种类加载器互相配合进行加载的，还可以加入自己定义的类加载器。称为 **类加载器的双亲委派模型**，这里类加载器之间的父子关系一般不会以继承的关系来实现，而是都使用**组合关系**来复用父加载器的。

​ **4.双亲委托模型的工作原理**

​ 是当一个类加载器收到了类加载的请求，它首先不会自己去尝试加载这个类，而是把这个请求委派给父类加载器去完成，每一个层次的类加载都是如此，因此所有的加载请求最终都应该传送到顶层的启动类加载器中，只有当父加载器反馈自己无法加载这个加载请求的时候，子加载器才会尝试自己去加载。

​ <strong>5.使用双亲委派模型好处？（原因）</strong>

​ 第一：可以避免重复加载，当父亲已经加载了该类的时候，子类不需要再次加载。

​ 第二：考虑到安全因素，如果不使用这种委托模式，那我们就可以随时使用自定义的String来动态替代java核心api中定义类型，这样会存在非常大的安全隐患，而双亲委托的方式，就可以避免这种情况，因为String已经在启动时被加载，所以用户自定义类是无法加载一个自定义的类装载器。
