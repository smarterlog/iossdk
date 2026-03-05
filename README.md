# AIPipe iOS/macOS SDK

AIPipe iOS/macOS SDK 用于在 iOS 和 macOS 应用中捕获异常和日志，并自动上报到 AIPipe 服务器进行 AI 分析。

## 功能特性

- ✅ **自动异常捕获** - 捕获未处理的异常和信号崩溃
- ✅ **批量上报** - 智能批量上报，减少网络请求
- ✅ **本地缓存** - 网络失败时自动缓存到 UserDefaults，稍后重试
- ✅ **自动重试** - 失败自动重试，最多3次
- ✅ **轻量级** - 仅依赖 Foundation 框架
- ✅ **易于集成** - 简单的 API，几行代码即可集成
- ✅ **支持 iOS 和 macOS** - 同时支持 iOS 11.0+ 和 macOS 10.13+

## 安装

### 使用 CocoaPods（推荐）

1. 在 `Podfile` 中添加：

```ruby
pod 'AIPipe', :path => '../sdk/ios'
```

2. 运行：

```bash
pod install
```

### 手动集成

1. 将 `AIPipe` 目录中的所有文件添加到你的项目中
2. 确保链接 Foundation 框架

## 快速开始

### iOS 应用

#### 1. 初始化 SDK

在 `AppDelegate` 的 `application:didFinishLaunchingWithOptions:` 方法中初始化：

```objc
#import "AIPipe.h"

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    // 初始化 AIPipe SDK
    [AIPipe initializeWithAPIKey:@"your-api-key" 
                        endpoint:@"https://api.example.com/api/v1"];
    
    return YES;
}
```

### macOS 应用

#### 1. 初始化 SDK

在 `AppDelegate` 的 `applicationDidFinishLaunching:` 方法中初始化：

```objc
#import <Cocoa/Cocoa.h>
#import "AIPipe.h"

@interface AppDelegate : NSObject <NSApplicationDelegate>
@end

@implementation AppDelegate

- (void)applicationDidFinishLaunching:(NSNotification *)notification {
    // 初始化 AIPipe SDK
    [AIPipe initializeWithAPIKey:@"your-api-key" 
                        endpoint:@"https://api.example.com/api/v1"];
}

- (void)applicationWillTerminate:(NSNotification *)notification {
    // 应用退出时上报剩余日志
    [AIPipe flush];
}

@end
```

**注意**：macOS 应用使用 `NSApplicationDelegate` 而不是 `UIApplicationDelegate`，生命周期方法也不同。

### 2. 记录日志（iOS 和 macOS 通用）

```objc
// 记录错误日志
[AIPipe logWithLevel:@"ERROR" content:@"数据库连接失败"];

// 记录警告日志
[AIPipe logWithLevel:@"WARN" content:@"内存使用率过高"];

// 记录信息日志
[AIPipe logWithLevel:@"INFO" content:@"用户登录成功"];
```

### 3. 记录异常

```objc
@try {
    // 你的代码
} @catch (NSException *exception) {
    // 记录异常
    [AIPipe logException:exception];
}
```

### 4. 记录错误

```objc
NSError *error = ...;
if (error) {
    [AIPipe logError:error];
}
```

### 5. 手动上报

```objc
// 立即上报队列中的所有日志
[AIPipe flush];
```

## Swift 使用示例

```swift
import AIPipe

// 初始化
AIPipe.initialize(withAPIKey: "your-api-key", 
                endpoint: "https://api.example.com/api/v1")

// 记录日志
AIPipe.log(withLevel: "ERROR", content: "数据库连接失败")

// 记录异常
do {
    try someOperation()
} catch {
    let exception = NSException(name: NSExceptionName(rawValue: "CustomException"),
                                reason: error.localizedDescription,
                                userInfo: nil)
    AIPipe.logException(exception)
}

// 记录错误
let error: NSError = ...
AIPipe.logError(error)

// 立即上报
AIPipe.flush()
```

## 高级配置

### 自定义配置

```objc
#import "AIPipe.h"
#import "AIPipeConfig.h"

AIPipeConfig *config = [AIPipeConfig defaultConfig];
config.apiKey = @"your-api-key";
config.endpoint = @"https://api.example.com/api/v1";

// iOS 应用
config.source = @"ios-app";              // 自定义来源标识
config.format = @"ios";                   // 日志格式

// macOS 应用
// config.source = @"macos-app";          // macOS 应用标识
// config.format = @"macos";              // macOS 日志格式

config.topic = @"mobile";                 // 日志主题
config.batchSize = 20;                    // 批量大小（默认10）
config.batchTimeoutMs = 10000;            // 批量超时（默认5000ms）
config.maxRetries = 5;                   // 最大重试次数（默认3）
config.enabled = YES;                     // 是否启用

[AIPipe initializeWithConfig:config];
```

**注意**：SDK 会自动检测运行平台，默认配置中：
- iOS 应用：`source = "ios"`, `format = "ios"`
- macOS 应用：`source = "macos"`, `format = "macos"`

### 启用/禁用 SDK

```objc
// 禁用 SDK
[AIPipe setEnabled:NO];

// 启用 SDK
[AIPipe setEnabled:YES];
```

## API 参考

### 类方法

#### `+initializeWithAPIKey:endpoint:`

使用 API Key 和 Endpoint 初始化 SDK。

**参数：**
- `apiKey` - AIPipe API 密钥
- `endpoint` - API 端点 URL（例如：`https://api.example.com/api/v1`）

#### `+initializeWithConfig:`

使用自定义配置初始化 SDK。

**参数：**
- `config` - AIPipeConfig 配置对象

#### `+logWithLevel:content:format:`

记录日志。

**参数：**
- `level` - 日志级别（ERROR, WARN, INFO, DEBUG 等）
- `content` - 日志内容
- `format` - 日志格式（可选，默认使用配置中的 format）

#### `+logWithLevel:content:`

记录日志（使用默认格式）。

#### `+logException:format:`

记录异常。

**参数：**
- `exception` - NSException 异常对象
- `format` - 日志格式（可选）

#### `+logException:`

记录异常（使用默认格式）。

#### `+logError:format:`

记录错误。

**参数：**
- `error` - NSError 错误对象
- `format` - 日志格式（可选）

#### `+logError:`

记录错误（使用默认格式）。

#### `+flush`

立即上报队列中的所有日志。

#### `+setEnabled:`

设置是否启用 SDK。

**参数：**
- `enabled` - 是否启用（YES/NO）

#### `+sharedInstance`

获取 SDK 实例（用于高级用法）。

## 工作原理

1. **异常捕获**：SDK 设置全局异常处理器和信号处理器，自动捕获未处理的异常和崩溃信号
2. **日志队列**：所有日志先加入内存队列
3. **批量上报**：当队列达到批量大小（默认10条）或超时（默认5秒）时，自动批量上报
4. **本地缓存**：网络失败时，日志保存到 UserDefaults，下次启动时自动上报
5. **自动重试**：上报失败时自动重试，最多3次

## 数据格式

SDK 上报的数据格式符合 AIPipe API 规范：

```json
{
  "logs": [
    {
      "content": "错误信息...",
      "format": "ios",
      "level": "ERROR",
      "timestamp": "2024-01-01T00:00:00.000Z",
      "topic": "mobile"
    }
  ],
  "source": "ios",
  "topic": "mobile"
}
```

## 最佳实践

1. **在 AppDelegate 中初始化**：确保 SDK 在整个应用生命周期中可用
2. **使用 try-catch**：在关键代码处捕获异常并记录
3. **合理使用日志级别**：ERROR 用于错误，WARN 用于警告，INFO 用于信息
4. **应用退出时上报**：在应用退出时调用 `[AIPipe flush]` 确保日志不丢失

## 示例代码

### iOS AppDelegate 完整示例

```objc
#import "AppDelegate.h"
#import "AIPipe.h"

@implementation AppDelegate

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    // 初始化 AIPipe SDK
    [AIPipe initializeWithAPIKey:@"your-api-key" 
                        endpoint:@"https://api.example.com/api/v1"];
    
    return YES;
}

- (void)applicationWillTerminate:(UIApplication *)application {
    // 应用退出时上报剩余日志
    [AIPipe flush];
}

@end
```

### macOS AppDelegate 完整示例

```objc
#import <Cocoa/Cocoa.h>
#import "AIPipe.h"

@interface AppDelegate : NSObject <NSApplicationDelegate>
@end

@implementation AppDelegate

- (void)applicationDidFinishLaunching:(NSNotification *)notification {
    // 初始化 AIPipe SDK
    [AIPipe initializeWithAPIKey:@"your-api-key" 
                        endpoint:@"https://api.example.com/api/v1"];
}

- (void)applicationWillTerminate:(NSNotification *)notification {
    // 应用退出时上报剩余日志
    [AIPipe flush];
}

- (NSApplicationTerminateReply)applicationShouldTerminate:(NSApplication *)sender {
    // 在应用终止前上报日志
    [AIPipe flush];
    return NSTerminateNow;
}

@end
```

### ViewController 中使用示例

```objc
#import "ViewController.h"
#import "AIPipe.h"

@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    
    @try {
        // 你的代码
        [self doSomething];
    } @catch (NSException *exception) {
        // 记录异常
        [AIPipe logException:exception];
    }
}

- (void)doSomething {
    // 记录操作日志
    [AIPipe logWithLevel:@"INFO" content:@"用户执行了某个操作"];
}

@end
```

## 故障排查

### SDK 未初始化

确保在 `AppDelegate` 的 `application:didFinishLaunchingWithOptions:` 中调用了初始化方法。

### 日志未上报

1. 检查网络连接
2. 确认 API Key 和 Endpoint 配置正确
3. 检查日志级别，确保 SDK 已启用
4. 查看控制台中的 AIPipe 日志

### 性能问题

SDK 设计为轻量级，对应用性能影响极小。如果遇到性能问题：

1. 调整批量大小和超时时间
2. 在非关键路径禁用 SDK
3. 使用采样率控制上报频率

## 版本历史

### 1.0.0

- 初始版本
- 支持异常捕获和日志上报
- 支持批量上报和本地缓存
- 支持自动重试
- 支持 iOS 和 macOS

## 许可证

MIT License

## 支持

如有问题或建议，请提交 Issue 或联系支持团队。

