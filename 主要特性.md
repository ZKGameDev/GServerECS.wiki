# GServerECS 项目中文 Wiki

## 一、项目概述
GServerECS 是一个专门为 Java 游戏服务器设计和开发的开源实体组件系统（ECS）框架。该框架提供了完整的 ECS 架构支持，具备运行时组件添加/移除、系统执行顺序控制、实体/组件的即时和延迟加载等关键特性，适用于游戏服务器场景，单个进程可创建多个 EcsWorld 实例，每个实例对应一个游戏房间（Room）或场景（Scene），且每个 EcsWorld 设计为线程受限，仅可在创建它的线程内访问，不支持跨线程调用。

## 二、主要特性

### （一）核心功能
1. **实体管理**：灵活的实体创建、销毁和生命周期管理。
2. **组件系统**：支持动态添加/移除组件，且组件类型安全。
3. **系统执行**：灵活的系统更新机制，支持多种执行模式。
4. **实体原型**：基于组件组合的实体原型系统。

### （二）高级特性
1. **系统分组**：支持系统分组管理，便于组织复杂逻辑。
2. **执行顺序控制**：通过注解精确控制系统的执行顺序。
3. **延迟命令**：支持延迟执行的实体操作命令。
4. **实体工厂**：工厂模式创建实体，简化实体实例化。
5. **自动扫描**：基于包扫描自动发现和注册系统、组件、工厂。

## 三、系统要求
1. **Java**：21 或更高版本
2. **Maven**：3.6 或更高版本
3. **依赖**：
    - Log4j2 (2.24.3+)
    - JUnit 5 (用于测试)

## 四、快速开始

### （一）添加依赖
在项目的 `pom.xml` 文件中添加以下依赖：
```xml
<dependency>
    <groupId>org.kgame</groupId>
    <artifactId>kgame-lib-ecs</artifactId>
    <version>1.0.1</version>
</dependency>
```

### （二）创建组件
```java
public class PositionComponent implements EcsComponent {
    public float x, y, z;
}

public class HealthComponent implements EcsComponent {
    public int currentHealth;
    public int maxHealth;
}
```

### （三）创建系统
```java
@UpdateInGroup(GameSystemGroup.class) 
// 未使用 @UpdateInGroup 注解的系统属于顶层系统，与 SystemGroups 同级，由 EcsWorld 直接调度
public class MovementSystem extends EcsUpdateSystemOne<PositionComponent> {
    
    @Override
    protected void update(Entity entity, PositionComponent position) {
        // 更新位置逻辑
        position.x += 1.0f;
    }
}
```

### （四）创建系统组
```java
public class GameSystemGroup extends EcsSystemGroup {
    // 系统组实现
    @Override
    protected void onStart() {

    }

    @Override
    protected void onStop() {
  
    }
}
```

### （五）使用 ECS 世界
```java
public class Game {
    private EcsWorld world;
    
    public void init() {
        // 创建 ECS 世界，指定要扫描的包名
        world = EcsWorld.generateInstance("com.example.game");
        // 可以设置自定义上下文
        world.setContext(this);
    }
    
    public void update(long currentTime) {
        // 更新 ECS 世界
        world.update(currentTime);
    }
    
    public void createPlayer() {
        // 通过工厂创建玩家实体
        Entity player = world.createEntity(PlayerFactory.class);
    }
    
    public void cleanup() {
        world.close();
    }
}
```

### （六）实体操作
```java
// 获取组件
PositionComponent position = entity.getComponent(PositionComponent.class);

// 检查组件
if (entity.hasComponent(HealthComponent.class)) {
    // 处理逻辑
}

// 添加组件
entity.addComponent(new HealthComponent());

// 移除组件
entity.removeComponent(PositionComponent.class);

// 销毁实体
world.requestDestroyEntity(entity);
```

## 五、项目结构
```
src/
├── main/java/org/kgame/lib/ecs/
│   ├── annotation/          # 注解定义
│   ├── command/            # 命令系统
│   ├── core/               # 核心实现
│   ├── exception/          # 异常定义
│   ├── extensions/         # 扩展功能
│   └── tools/              # 工具类
└── test/java/org/kgame/lib/ecstest/
    ├── component/          # 组件测试
    │   ├── add/            # 组件添加测试
    │   └── remove/         # 组件移除测试
    ├── entity/             # 实体测试
    │   ├── add/            # 实体添加测试
    │   └── remove/         # 实体移除测试
    ├── system/             # 系统测试
    │   ├── interval/       # 系统间隔测试
    │   ├── mixed/          # 混合系统测试
    │   └── order/          # 系统顺序测试
    │       ├── custom/     # 自定义顺序测试
    │       └── def/        # 默认顺序测试
    └── dispose/            # 资源清理测试
```

## 六、系统组（EcsSystemGroup）

### （一）系统组特性
1. **自动管理**：系统组会自动扫描并管理所有使用 `@UpdateInGroup` 注解标记的系统。
2. **执行顺序**：系统组内的系统会按照 `@UpdateAfterSystem` 和 `@UpdateBeforeSystem` 注解定义的顺序执行。
3. **生命周期**：系统组具有完整的生命周期管理，包括初始化、更新和销毁。
4. **动态管理**：支持在运行时添加和移除 System。

### （二）系统组层次结构
```
EcsWorld
├── 顶层系统 (未使用 @UpdateInGroup 注解)
│   ├── SystemA
│   └── SystemB
└── 系统组
    ├── GameSystemGroup
    │   ├── InputSystem
    │   ├── LogicSystem
    │   └── RenderSystem
    └── PhysicsSystemGroup
        ├── CollisionSystem
        └── MovementSystem
```

## 七、注解
GServerECS 提供了丰富的注解来控制系统的行为，例如 `@UpdateInGroup`、`@UpdateAfterSystem`、`@UpdateBeforeSystem`、`@AlwaysUpdate`、`@UpdateIntervalTime` 等，具体使用方法可参考代码中的注释和示例。

## 八、测试示例
项目包含丰富的测试用例，展示了各种功能的使用方法：
1. **组件操作测试**：演示组件的添加、移除操作（立即和延迟）。
2. **实体操作测试**：演示实体的创建、销毁操作（立即和延迟）。
3. **系统测试**：演示系统执行顺序控制、更新间隔功能和复杂系统组合的使用。
4. **资源清理测试**：演示 ECS 世界销毁和资源清理功能。

## 九、许可证
本项目采用 Apache License 2.0 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情。

## 十、相关链接
- [项目主页](https://github.com/ZKGameDev/GServerECS)
- [问题反馈](https://github.com/ZKGameDev/GServerECS/issues)

## 十一、联系方式
如有问题或建议，请通过以下方式联系：
- 提交 Issue: [GitHub Issues](https://github.com/ZKGameDev/GServerECS/issues)
- 邮箱: chinazhangk@gmail.com