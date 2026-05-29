# Basic Android Starter

这是一个给 Android 入门工程师准备的最基础原生 Android 工程。

## 你能学到什么

- Android 工程最基本的目录结构
- `MainActivity` 是怎么作为入口页面启动的
- `AndroidManifest.xml` 的作用
- XML 布局文件与 Kotlin 页面代码的关系
- Gradle 构建文件的基本写法

## 工程结构

```text
basic-android-starter/
├── app/
│   ├── build.gradle.kts
│   ├── proguard-rules.pro
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/example/basicandroidstarter/MainActivity.kt
│       └── res/
│           ├── layout/activity_main.xml
│           └── values/
├── build.gradle.kts
├── gradle.properties
├── settings.gradle.kts
└── README.md
```

## 核心文件说明

### 1. `settings.gradle.kts`

声明这是一个 Gradle 多模块工程，并包含 `app` 模块。

### 2. `build.gradle.kts`

根目录构建文件，主要负责声明 Android 插件和 Kotlin 插件版本。

### 3. `app/build.gradle.kts`

App 模块的构建文件，重点包括：

- `namespace` 和 `applicationId`
- `compileSdk`、`minSdk`、`targetSdk`
- 依赖库配置
- Java/Kotlin 版本配置

### 4. `AndroidManifest.xml`

这是 Android 应用的清单文件，主要声明：

- 应用信息
- 主题
- 启动页 Activity
- 应用入口 `MAIN` 和 `LAUNCHER`

### 5. `MainActivity.kt`

这是应用启动后进入的第一个页面。

这里最重要的一句是：

```kotlin
setContentView(R.layout.activity_main)
```

它表示把 `activity_main.xml` 这个布局文件显示到屏幕上。

### 6. `activity_main.xml`

这是页面布局文件，使用 XML 描述界面。当前示例里只有两个 `TextView`，方便你先理解：

- 页面代码负责逻辑
- XML 负责界面

## 如何打开这个工程

### 方式一：使用 Android Studio

1. 打开 Android Studio
2. 选择 `Open`
3. 打开 `basic-android-starter` 目录
4. 等待 Gradle Sync 完成
5. 连接模拟器或真机
6. 点击运行

## 运行前你需要准备

- Android Studio 最新稳定版
- Android SDK 34
- JDK 17
- 一个模拟器或 Android 真机

## 建议学习顺序

1. 先看 `app/src/main/java/.../MainActivity.kt`
2. 再看 `app/src/main/res/layout/activity_main.xml`
3. 然后看 `app/src/main/AndroidManifest.xml`
4. 最后看 `app/build.gradle.kts`

## 你可以自己尝试的练习

### 练习 1：修改页面文字

打开 `strings.xml`，修改 `hello_android` 和 `intro_text`。

### 练习 2：增加一个按钮

在 `activity_main.xml` 中增加一个 `Button`。

### 练习 3：点击按钮弹提示

在 `MainActivity.kt` 里给按钮绑定点击事件，并使用 `Toast` 显示提示信息。

示例代码如下：

```kotlin
Toast.makeText(this, "按钮被点击了", Toast.LENGTH_SHORT).show()
```

## 下一步建议

学完这个工程后，可以继续练习：

- `Button` 点击事件
- `EditText` 输入框
- `RecyclerView` 列表
- Activity 页面跳转
- Fragment 基础
- ViewBinding
- 网络请求和 JSON 解析

## 说明

这个工程追求的是“最小可理解”，不是“功能完整”。

如果你愿意，我下一步可以继续帮你补一版：

- 带按钮点击事件的版本
- 带页面跳转的版本
- 带网络请求的入门版本
- 带 ViewBinding 的推荐版本
