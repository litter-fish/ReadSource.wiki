1. 从ClassLoader引出spi

    ClassLoader的简单介绍

        Class的装载大体上可以分为加载类、连接类和初始化三个阶段,在这三个阶段中,所有的Class都是由ClassLoader进行加载的,然后Java虚拟机负责连接、初始化等操作。也就是说,无法通过ClassLoader去改变类的连接和初始化行为。

        Java虚拟机会创建三类ClassLoader,分别是

        1. BootStrap ClassLoader(启动类加载器)
        2. Extension ClassLoader(扩展类加载器)
        3. APP ClassLoader(应用类加载器,也称为系统类加载器)
        4. 自定义ClassLoader
        
    ClassLoader双亲委托模式

        在ClassLoader的结构中,字段parent,表示当前的ClassLoader的双亲是谁。在类加载的过程中,会递归向上查找请求加载处理。

        如图,应用类加载器的双亲为扩展类加载器,扩展类加载器的双亲为启动类加载器。
![16c6562b34eaa153e6be9250de7167c3.png](evernotecid://4BE1E756-3307-44B8-9C84-006EF846A03B/appyinxiangcom/25877309/ENResource/p46)


    双亲委托模式:

        在类加载的时候, 系统会判断当前类是否已经被加载,
        如果被加载, 就会直接返回可用的类, 否则就会尝试加载,
        在尝试加载时, 会先请求双亲处理, 如果双亲请求失败, 则会自己加载。

    双亲委托模式的弊端

        顶层的类加载器, 无法访问底层的类加载器所加载的类。
![85d3dd21957b613a2b4fc73e709a8ec4.png](evernotecid://4BE1E756-3307-44B8-9C84-006EF846A03B/appyinxiangcom/25877309/ENResource/p47)


    双亲委托模式的补充

        把核心类(rt.jar)中提供外部服务, 可由应用层自行实现的接口, 这种方式称为spi。

        上层加载器类访问由下层加载器加载的类，即实现spi接口的原理

            通过Thread中的俩方法，

                public ClassLoader getContextClassLoader()//获取线程中的上下文加载器
                public void setContextClassLoader(ClassLoader cl)//设置线程中的上下文加载器
            
            把一个ClassLoader置于一个线程的实例之中, 使该ClassLoader成为一个相对共享的实例
            
![2278d4a49414e414c6c165e6ba4f6eb0.png](evernotecid://4BE1E756-3307-44B8-9C84-006EF846A03B/appyinxiangcom/25877309/ENResource/p48)


2. getExtensionLoader 方法用于从缓存中获取与拓展类对应的 ExtensionLoader，若缓存未命中，则创建一个新的实例

    
```
public static <T> ExtensionLoader<T> getExtensionLoader(Class<T> type) {
        ......
        ExtensionLoader<T> loader =
            (ExtensionLoader<T>) EXTENSION_LOADERS.get(type);
        if (loader == null) {
            // 创建一个新的实例
            EXTENSION_LOADERS.putIfAbsent(type, new ExtensionLoader<T>(type));
            loader = (ExtensionLoader<T>) EXTENSION_LOADERS.get(type);
        }
        return loader;
    }
```

3. 通过 ExtensionLoader 的 getExtension 方法获取拓展类对象
    
   
```
 public T getExtension(String name) {
        if (name == null || name.length() == 0)
            throw new IllegalArgumentException("Extension name == null");
        if ("true".equals(name)) {
            // 获取默认的拓展实现类
            return getDefaultExtension();
        }
        // Holder，顾名思义，用于持有目标对象
        Holder<Object> holder = cachedInstances.get(name);
        if (holder == null) {
            cachedInstances.putIfAbsent(name, new Holder<Object>());
            holder = cachedInstances.get(name);
        }
        Object instance = holder.get();
        // 双重检查
        if (instance == null) {
            synchronized (holder) {
                instance = holder.get();
                if (instance == null) {
                    // 创建拓展实例
                    instance = createExtension(name);
                    // 设置实例到 holder 中
                    holder.set(instance);
                }
            }
        }
        return (T) instance;
    }
```

4. 创建拓展对象

   
```
 /**
     * 通过 getExtensionClasses 获取所有的拓展类
     * 通过反射创建拓展对象
     * 向拓展对象中注入依赖  --- Dubbo IOC 的具体实现
     * 将拓展对象包裹在相应的 Wrapper 对象中 --- Dubbo AOP 的具体实现
     */
    private T createExtension(String name) {
        // 从配置文件中加载所有的拓展类，可得到“配置项名称”到“配置类”的映射关系表
        Class<?> clazz = getExtensionClasses().get(name);
        if (clazz == null) {
            throw findException(name);
        }
        try {
            T instance = (T) EXTENSION_INSTANCES.get(clazz);
            if (instance == null) {
                // 通过反射创建实例
                EXTENSION_INSTANCES.putIfAbsent(clazz, clazz.newInstance());
                instance = (T) EXTENSION_INSTANCES.get(clazz);
            }
            // 向实例中注入依赖
            injectExtension(instance);
            Set<Class<?>> wrapperClasses = cachedWrapperClasses;//?????
            if (wrapperClasses != null && !wrapperClasses.isEmpty()) {
                // 循环创建 Wrapper 实例
                for (Class<?> wrapperClass : wrapperClasses) {
                    // 将当前 instance 作为参数传给 Wrapper 的构造方法，并通过反射创建 Wrapper 实例。
                    // 然后向 Wrapper 实例中注入依赖，最后将 Wrapper 实例再次赋值给 instance 变量
                    instance = injectExtension(
                        (T) wrapperClass.getConstructor(type).newInstance(instance));
                }
            }
            return instance;
        } catch (Throwable t) {
            throw new IllegalStateException("...");
        }
    }
```

5. 获取所有的拓展类
    
    
```
/**
     * 根据配置文件解析出拓展项名称到拓展类的映射关系表（Map<名称, 拓展类>）
     * 根据拓展项名称从映射关系表中取出相应的拓展类
     */
    private Map<String, Class<?>> getExtensionClasses() {
        // 从缓存中获取已加载的拓展类
        Map<String, Class<?>> classes = cachedClasses.get();
        // 双重检查
        if (classes == null) { //先检查缓存，若缓存未命中，则通过 synchronized 加锁。加锁后再次检查缓存，并判空。
            synchronized (cachedClasses) {
                classes = cachedClasses.get();
                if (classes == null) {
                    // 加载拓展类
                    classes = loadExtensionClasses();
                    cachedClasses.set(classes);
                }
            }
        }
        return classes;
    }
```

6. loadExtensionClasses 加载拓展类
    
   
```
 /**
     * 一是对 SPI 注解进行解析，二是调用 loadDirectory 方法加载指定文件夹配置文件。
     */
    private Map<String, Class<?>> loadExtensionClasses() {
        // 获取 SPI 注解，这里的 type 变量是在调用 getExtensionLoader 方法时传入的
        final SPI defaultAnnotation = type.getAnnotation(SPI.class);
        if (defaultAnnotation != null) {
            String value = defaultAnnotation.value();
            if ((value = value.trim()).length() > 0) {
                // 对 SPI 注解内容进行切分
                String[] names = NAME_SEPARATOR.split(value);
                // 检测 SPI 注解内容是否合法，不合法则抛出异常
                if (names.length > 1) {
                    throw new IllegalStateException("more than 1 default extension name on extension...");
                }

                // 设置默认名称，参考 getDefaultExtension 方法
                if (names.length == 1) {
                    cachedDefaultName = names[0];
                }
            }
        }

        Map<String, Class<?>> extensionClasses = new HashMap<String, Class<?>>();
        // 加载指定文件夹下的配置文件
        loadDirectory(extensionClasses, DUBBO_INTERNAL_DIRECTORY);
        loadDirectory(extensionClasses, DUBBO_DIRECTORY);
        loadDirectory(extensionClasses, SERVICES_DIRECTORY);
        return extensionClasses;
    }
```

7. 加载配置文件

    
```
/**
     * 通过 classLoader 获取所有资源链接，然后再通过 loadResource 方法加载资源     */
    private void loadDirectory(
            Map<String, Class<?>> extensionClasses, String dir) {
        // fileName = 文件夹路径 + type 全限定名
        String fileName = dir + type.getName();
        try {
            Enumeration<java.net.URL> urls;
            ClassLoader classLoader = findClassLoader();
            // 根据文件名加载所有的同名文件
            if (classLoader != null) {
                urls = classLoader.getResources(fileName);
            } else {
                urls = ClassLoader.getSystemResources(fileName);
            }
            if (urls != null) {
                while (urls.hasMoreElements()) {
                    java.net.URL resourceURL = urls.nextElement();
                    // 加载资源
                    loadResource(extensionClasses, classLoader, resourceURL);
                }
            }
        } catch (Throwable t) {
            logger.error("...");
        }
    }
```

8. 加载资源

   
```
 /**
     * loadResource 方法用于读取和解析配置文件，并通过反射加载类，最后调用 loadClass 方法进行其他操作
     */
    private void loadResource(Map<String, Class<?>> extensionClasses,
                    ClassLoader classLoader, java.net.URL resourceURL) {
        try {
            BufferedReader reader = new BufferedReader(
                new InputStreamReader(resourceURL.openStream(), "utf-8"));
            try {
                String line;
                // 按行读取配置内容
                while ((line = reader.readLine()) != null) {
                    // 定位 # 字符
                    final int ci = line.indexOf('#');
                    if (ci >= 0) {
                        // 截取 # 之前的字符串，# 之后的内容为注释，需要忽略
                        line = line.substring(0, ci);
                    }
                    line = line.trim();
                    if (line.length() > 0) {
                        try {
                            String name = null;
                            int i = line.indexOf('=');
                            if (i > 0) {
                                // 以等于号 = 为界，截取键与值
                                name = line.substring(0, i).trim();
                                line = line.substring(i + 1).trim();
                            }
                            if (line.length() > 0) {
                                // 加载类，并通过 loadClass 方法对类进行缓存
                                loadClass(extensionClasses, resourceURL, 
                                          Class.forName(line, true, classLoader), name);
                            }
                        } catch (Throwable t) {
                            IllegalStateException e = new IllegalStateException("Failed to load extension class...");
                        }
                    }
                }
            } finally {
                reader.close();
            }
        } catch (Throwable t) {
            logger.error("Exception when load extension class...");
        }
    }
```

9. 操作缓存

```
    private void loadClass(
        Map<String, Class<?>> extensionClasses, java.net.URL resourceURL, 
        Class<?> clazz, String name) throws NoSuchMethodException {
        
        if (!type.isAssignableFrom(clazz)) {
            throw new IllegalStateException("...");
        }

        // 检测目标类上是否有 Adaptive 注解
        if (clazz.isAnnotationPresent(Adaptive.class)) {
            if (cachedAdaptiveClass == null) {
                // 设置 cachedAdaptiveClass缓存
                cachedAdaptiveClass = clazz;
            } else if (!cachedAdaptiveClass.equals(clazz)) {
                throw new IllegalStateException("...");
            }
            
        // 检测 clazz 是否是 Wrapper 类型
        } else if (isWrapperClass(clazz)) {
            Set<Class<?>> wrappers = cachedWrapperClasses;
            if (wrappers == null) {
                cachedWrapperClasses = new ConcurrentHashSet<Class<?>>();
                wrappers = cachedWrapperClasses;
            }
            // 存储 clazz 到 cachedWrapperClasses 缓存中
            wrappers.add(clazz);
            
        // 程序进入此分支，表明 clazz 是一个普通的拓展类
        } else {
            // 检测 clazz 是否有默认的构造方法，如果没有，则抛出异常
            clazz.getConstructor();
            if (name == null || name.length() == 0) {
                // 如果 name 为空，则尝试从 Extension 注解中获取 name，或使用小写的类名作为 name
                name = findAnnotationName(clazz);
                if (name.length() == 0) {
                    throw new IllegalStateException("...");
                }
            }
            // 切分 name
            String[] names = NAME_SEPARATOR.split(name);
            if (names != null && names.length > 0) {
                Activate activate = clazz.getAnnotation(Activate.class);
                if (activate != null) {
                    // 如果类上有 Activate 注解，则使用 names 数组的第一个元素作为键，
                    // 存储 name 到 Activate 注解对象的映射关系
                    cachedActivates.put(names[0], activate);
                }
                for (String n : names) {
                    if (!cachedNames.containsKey(clazz)) {
                        // 存储 Class 到名称的映射关系
                        cachedNames.put(clazz, n);
                    }
                    Class<?> c = extensionClasses.get(n);
                    if (c == null) {
                        // 存储名称到 Class 的映射关系
                        extensionClasses.put(n, clazz);
                    } else if (c != clazz) {
                        throw new IllegalStateException("...");
                    }
                }
            }
        }
    }
```

10. Dubbo IOC
    
   
```
 /**
     * Dubbo IOC 是通过 setter 方法注入依赖。
     * Dubbo 首先会通过反射获取到实例的所有方法，
     * 然后再遍历方法列表，检测方法名是否具有 setter 方法特征。
     * 若有，则通过 ObjectFactory 获取依赖对象，
     * 最后通过反射调用 setter 方法将依赖设置到目标对象中
     */
    private T injectExtension(T instance) {
        try {
            if (objectFactory != null) {
                // 遍历目标类的所有方法
                for (Method method : instance.getClass().getMethods()) {
                    // 检测方法是否以 set 开头，且方法仅有一个参数，且方法访问级别为 public
                    if (method.getName().startsWith("set")
                        && method.getParameterTypes().length == 1
                        && Modifier.isPublic(method.getModifiers())) {
                        // 获取 setter 方法参数类型
                        Class<?> pt = method.getParameterTypes()[0];
                        try {
                            // 获取属性名，比如 setName 方法对应属性名 name
                            String property =
                                method.getName().length() > 3
                                ? method
                                    .getName()
                                    .substring(3, 4).toLowerCase()
                                    +
                                    method.getName().substring(4)
                                : "";
                            // begin
                                // 从 ObjectFactory 中获取依赖对象
                                // objectFactory 变量的类型为 AdaptiveExtensionFactory，AdaptiveExtensionFactory 内部维护了一个 ExtensionFactory 列表，用于存储其他类型的 ExtensionFactory。
                                // Dubbo 目前提供了两种 ExtensionFactory，分别是 SpiExtensionFactory 和 SpringExtensionFactory
                            // end
                            Object object = objectFactory
                                                .getExtension(pt, property);
                            if (object != null) {
                                // 通过反射调用 setter 方法设置依赖
                                method.invoke(instance, object);
                            }
                        } catch (Exception e) {
                            logger.error("fail to inject via method...");
                        }
                    }
                }
            }
        } catch (Exception e) {
            logger.error(e.getMessage(), e);
        }
        return instance;
    }
```

11. AdaptiveExtensionFactory

    
```
public <T> T getExtension(Class<T> type, String name) {
        //factories=[SpiExtensionFactory,SpringExtensionFactory]
        //遍历获取spi,先从SpiExtensionFactory获取,如果没有, 再从SpringExtensionFactory获取
        for (ExtensionFactory factory : factories) {
            T extension = factory.getExtension(type, name);
            if (extension != null) {
                return extension;
            }
        }
        return null;
    }
```