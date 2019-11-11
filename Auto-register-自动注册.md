# Auto register/自动注册
* Annotation-based auto-registration tool/基于注解的自动注册工具
## 注册流程
1. DawnFoundation在`FMLPreInitializationEvent`阶段收集所有被支持的注解标记的元素，存入单例`RegisterManager`
2. 需要自动注册的Mod，在`FMLPreInitializationEvent`阶段使用`ModInfo`类内的建造者构造一个`ModInfo`实例，构造时，建造者会从`RegisterManager`根据modid取得本Mod所有可以注册的元素，处理完毕后分类存入`ModInfo`（暂时还是手动分类）
3. 需要自动注册的Mod在合适位置使用`RegisterManager`下的静态方法，传入`ModInfo`实例，进行注册
## Registration process
1. DawnFoundation gets all the supported elements which has supported annotation in the `FMLPreInitializationEvent` stage.After that,stores them in the singleton `RegisterManager`.
2. Mods that require automatic registration should construct a `ModInfo` instance using the builder in the `ModInfo` class in the `FMLPreInitializationEvent` phase.When constructing,the builder will get all the elements that can be registered by the mod from the `RegisterManager` according to the modid.After processing,store in ModInfo
3. The mod that needs to be automatically registered should uses the static method in `RegisterManager` in the appropriate location.
## 注解
### Registry
* 实现了`IForgeRegistryEntry.Impl<T>`类的元素可以使用该注解
* 只能添加在类上，处理注解时会扫描类内所有支持的静态字段，并获取字段对应实例
* 需要在对应的`RegistryEvent.Register<T>`事件内手动调用对应`RegisterManager`的静态方法注册
* 目前支持Item、Block、Enchantment、Potion、PotionType、VillagerRegistry.VillagerProfession、Biome、SoundEvent、KeyBinding(仅客户端)
* 若扫描到的Item和Block拥有`IModelRegistry`接口，则会使用接口的方法注册模型而不是默认方法
### Skip
* 只有在使用了Registry里才会生效
* 只能添加在字段上
* 使用此注解后，会跳过该字段的自动注册
### OreDict
* 只能添加在字段上，若字段没有继承于`Item`或`Block`，则会打印警告
* 只在拥有Registry的类内生效
* 用于注册矿物词典
### Smeltable
* 只能添加在字段上，若字段没有继承于`Item`或`Block`，则会打印警告
* 只在拥有Registry的类内生效
* 用于注册熔炉燃烧
### EntityRegistry
* 只能添加在类上，如果该类没有继承于`Entity`，会在收集时报错
* 如果`hasCustomFunction();`返回了true，会扫描该类内拥有EntityRegistry.Custom注解的方法，若数量不是1或方法返回值不是`EntityEntry`会抛异常
* EntityRegistry.Custom注解用于自定义生物的注册方法
### EntityRenderer
* 只能添加在类上
* 用于绑定生物的渲染类
### TileEntityRegistry
* 只能添加在类上，如果该类没有继承于`TileEntity`，会在收集时报错
* 用于注册TileEntity
### TESRRegistry
* 只能添加在类上
* 用于绑定TESR
### ~~GuiHandler~~
* ~~只能添加到字段上，会获取字段对应实例~~
* ~~自动添加IGuiHandler到Network里~~
* ~~该类没有实现IGuiHandler会报错~~
* ~~根本没啥用~~
### DimensionTypeRegistry
* 注册维度
* 只能添加在类上，如果该类没有继承于`WorldProvider`，会在收集时报错