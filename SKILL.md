---
name: c-cpp-coding-standard
description: C/C++ 编码规范 skill，用于生成和审查符合团队编码规范的 C/C++ 代码。当用户编写、修改、审查 C 或 C++ 代码时，或者提到编码规范、代码风格、命名规范、代码审查等话题时，自动应用此规范。即使用户没有明确提到"规范"，只要涉及 C/C++ 代码的编写或审查，都应使用此 skill。
---

# C/C++ 编码规范

本规范适用于 C 语言项目，C++ 项目在不冲突时同样适用。当用户要求编写或审查 C/C++ 代码时，严格遵循以下规范。

## 工作模式

根据用户的请求自动判断工作模式：

- 生成代码：编写新代码时，所有输出代码都遵循本规范
- 审查代码：检查已有代码时，逐项对照规范，指出不符合的地方并给出修改建议

---

## 1. 命名规范

### 1.1 变量命名 — 匈牙利命名法（USB/位宽风格）

所有变量使用类型前缀标识其类型，前缀基于数据位宽（类似 USB 协议 bRequest / wValue / dwLength 的命名风格），一眼就能看出变量的类型和宽度，减少阅读代码时的心智负担。

| 前缀 | 类型 | 示例 |
|------|------|------|
| `by` | `uint8_t` / `int8_t` / `char` | `byInfo`, `byFlag`, `byType` |
| `w` | `uint16_t` / `int16_t` | `wValue`, `wIndex`, `wLength` |
| `dw` | `uint32_t` / `int32_t` | `dwTotal`, `dwOffset`, `dwCount` |
| `qw` | `uint64_t` / `int64_t` | `qwTimestamp`, `qwFileSize` |
| `f` | `float` | `fRate`, `fValue` |
| `d` | `double` | `dPrecision`, `dResult` |
| `bo` | `bool` / `BOOL` | `boEnabled`, `boValid` |
| `sz` | 字符串 (`char[]`) | `szName`, `szPath` |
| `p` | 指针 | `pBuffer`, `pNode` |
| `pp` | 二级指针 | `ppList`, `ppData` |
| `arr` | 数组 | `arrScores`, `arrItems` |
| `st` | 结构体变量 | `stUserInfo`, `stConfig` |
| `e` | 枚举变量 | `eState`, `eColor` |
| `fn` | 函数指针 | `fnCallback`, `fnHandler` |

前缀可以组合，比如 `pdwValue`（指向 uint32_t 的指针）、`pszBuffer`（指向字符串的指针）、`ppbyData`（指向 uint8_t 指针的指针）。

### 1.2 全局变量

全局变量加 `g_` 前缀，再结合匈牙利命名法：

```c
uint32_t g_dwUserCount;
char g_szAppName[64];
user_info_t* g_pstCurrentUser;
uint8_t g_byDeviceAddr;
uint16_t g_wPortNumber;
```

### 1.3 静态变量

静态变量加 `s_` 前缀：

```c
static uint32_t s_dwInstanceCount;
static char s_szCachePath[256];
static uint8_t s_byRetryCount;
```

### 1.4 函数命名 — 驼峰命名法

函数使用驼峰命名法（camelCase），函数名以动词开头，清晰表达函数的行为：

```c
int32_t createUser(const char* pszName);
int32_t deleteUser(uint32_t dwUserId);
user_info_t* getUserById(uint32_t dwUserId);
int32_t setUserName(uint32_t dwUserId, const char* pszName);

int32_t connectNet(const char* pszHost, uint16_t wPort);
int32_t disconnectNet(int32_t dwSocketFd);
int32_t sendData(int32_t dwSocketFd, const void* pData, uint32_t dwLen);
int32_t recvData(int32_t dwSocketFd, void* pBuffer, uint32_t dwMaxLen);

int32_t openFile(const char* pszPath, uint8_t byMode);
int32_t closeFile(int32_t dwFd);
int32_t readFile(int32_t dwFd, void* pBuffer, uint32_t dwSize);
int32_t writeFile(int32_t dwFd, const void* pData, uint32_t dwSize);
```

常用动词对：
- `create` / `destroy`
- `init` / `deinit`
- `get` / `set`
- `add` / `remove`
- `open` / `close`
- `start` / `stop`
- `enable` / `disable`
- `register` / `unregister`

### 1.5 宏和常量命名 — 带类型前缀

宏使用全大写 + 下划线，并通过前缀区分用途：

```c
// 定义类宏
#define DEF_MAX_BUFFER_SIZE     1024
#define DEF_DEFAULT_PORT        8080

// 常量类宏
#define CONST_PI                3.14159265f
#define CONST_GRAVITY           9.8f

// 返回码
#define RET_SUCCESS             0
#define RET_INVALID_PARAM       -1
#define RET_OUT_OF_MEMORY       -2
#define RET_FILE_NOT_FOUND      -3

// 状态码
#define STA_IDLE                0
#define STA_RUNNING             1
#define STA_STOPPED             2

// 标志位
#define FLAG_READ_ONLY          0x01
#define FLAG_WRITE_ONLY         0x02
#define FLAG_READ_WRITE         0x03

// 带参数的宏
#define MAX(a, b)               ((a) > (b) ? (a) : (b))
#define MIN(a, b)               ((a) < (b) ? (a) : (b))
#define ARRAY_SIZE(arr)         (sizeof(arr) / sizeof((arr)[0]))
```

### 1.6 结构体命名 — 小写下划线 + _t 后缀

```c
typedef struct user_info_t
{
	uint32_t dwUserId;
	char szUserName[64];
	char szEmail[128];
	uint8_t byAge;
	bool boActive;
} user_info_t;

// 使用
user_info_t stUser;
user_info_t* pstUser;
```

### 1.7 枚举命名 — 小写下划线 + _e 后缀

枚举类型使用小写下划线 + `_e` 后缀，枚举值使用 `E_类型名_值名` 全大写格式（枚举值保持 `E_` 前缀不变）：

```c
typedef enum user_state_e
{
	E_USER_STATE_OFFLINE = 0,
	E_USER_STATE_ONLINE,
	E_USER_STATE_BUSY,
	E_USER_STATE_AWAY
} user_state_e;

typedef enum error_code_e
{
	E_ERROR_CODE_SUCCESS = 0,
	E_ERROR_CODE_FAILED = -1,
	E_ERROR_CODE_TIMEOUT = -2,
	E_ERROR_CODE_INVALID = -3
} error_code_e;

// 使用
user_state_e eState = E_USER_STATE_ONLINE;
```

---

## 2. 代码格式

### 2.1 缩进

使用 Tab 缩进，不使用空格缩进。

### 2.2 大括号 — Allman 风格

左大括号独占一行。这样做让代码块的开始和结束在视觉上对齐，更容易扫读：

```c
int32_t createUser(const char* pszName)
{
	if (pszName == NULL)
	{
		return RET_INVALID_PARAM;
	}

	return RET_SUCCESS;
}

if (dwCount > 0)
{
	// do something
}
else if (dwCount == 0)
{
	// do something else
}
else
{
	// default case
}

switch (eState)
{
	case E_USER_STATE_ONLINE:
	{
		// handle online
		break;
	}
	default:
	{
		break;
	}
}
```

### 2.3 指针声明

星号 `*` 靠近类型。多个指针声明时，每个单独一行，避免 `int* piFirst, piSecond;` 这种容易误解的写法：

```c
int32_t* pdwValue;
char* pszName;
user_info_t* pstUser;
```

### 2.4 空格规范

- 运算符两边加空格：`int32_t dwResult = dwA + dwB;`
- 逗号后加空格：`init(dwId, pszName, byAge);`
- 关键字后加空格：`if (condition)`, `while (condition)`
- 函数名与括号之间不加空格：`createUser(pszName);`

### 2.5 空行规范

头文件、宏定义、类型定义、变量声明、函数之间各空一行，保持视觉分隔。

---

## 3. 注释规范

### 3.1 单行注释

使用 `//` 风格。

### 3.2 多行注释

使用 `/* */` 风格，每行以 ` * ` 开头对齐。

### 3.3 文件头注释

```c
/**
 * @file    filename.c
 * @brief   模块简要说明
 * @author  Author Name
 * @date    YYYY-MM-DD
 * @version 1.0.0
 *
 * @details
 * 详细说明。
 */
```

### 3.4 函数注释

```c
/**
 * @brief   函数简要说明
 * @param   pszName     [in] 参数说明
 * @param   pstOutUser  [out] 输出参数说明
 * @return  RET_SUCCESS 成功
 *          RET_INVALID_PARAM 参数无效
 * @note    补充说明
 */
```

---

## 4. 文件组织

### 4.1 头文件结构

头文件同样需要文件头 Doxygen 注释，和 `.c` 文件保持一致：

```c
/**
 * @file    module_name.h
 * @brief   模块简要说明
 * @author  Author Name
 * @date    YYYY-MM-DD
 * @version 1.0.0
 *
 * @details
 * 详细说明。
 */

#ifndef MODULE_NAME_H
#define MODULE_NAME_H

#ifdef __cplusplus
extern "C" {
#endif

#include <stdint.h>
#include <stdbool.h>

/* 宏定义 */
/* 类型定义 */
/* 枚举定义 */
/* 函数声明 */

#ifdef __cplusplus
}
#endif

#endif /* MODULE_NAME_H */
```

### 4.2 源文件结构

按以下顺序组织：
1. 文件头注释
2. 系统头文件
3. 项目头文件
4. 私有宏定义
5. 私有类型定义
6. 私有全局变量（static）
7. 私有函数声明（static）
8. 公共函数实现
9. 私有函数实现

### 4.3 文件命名

小写下划线风格：`user_manager.c` / `user_manager.h`

---

## 5. 编码实践

### 5.1 参数检查

函数开头先做参数校验，不合法直接返回错误码：

```c
int32_t setUserName(uint32_t dwUserId, const char* pszName)
{
	if (pszName == NULL)
	{
		return RET_INVALID_PARAM;
	}

	if (dwUserId <= 0)
	{
		return RET_INVALID_PARAM;
	}

	// 正常逻辑
	return RET_SUCCESS;
}
```

### 5.2 资源管理

根据场景灵活选择资源管理方式：

当函数中有多个资源需要分配和释放时，推荐使用 goto EXIT 模式做统一释放，避免遗漏：

```c
int32_t processFile(const char* pszPath)
{
	int32_t dwRet = RET_SUCCESS;
	FILE* pFile = NULL;
	char* pBuffer = NULL;

	pFile = fopen(pszPath, "r");
	if (pFile == NULL)
	{
		dwRet = RET_FILE_NOT_FOUND;
		goto EXIT;
	}

	pBuffer = (char*)malloc(DEF_BUFFER_SIZE);
	if (pBuffer == NULL)
	{
		dwRet = RET_OUT_OF_MEMORY;
		goto EXIT;
	}

	// 处理逻辑

EXIT:
	if (pBuffer != NULL)
	{
		free(pBuffer);
		pBuffer = NULL;
	}
	if (pFile != NULL)
	{
		fclose(pFile);
		pFile = NULL;
	}
	return dwRet;
}
```

当函数只有单一资源或逻辑简单时，直接提前 return 即可，不必强制使用 goto。

### 5.3 魔数处理

禁止使用魔数，用宏或枚举替代：

```c
// 错误
if (byState == 3)

// 正确
#define STA_CONNECTED   3
if (byState == STA_CONNECTED)
```

---

## 6. 审查清单

审查代码时，按以下顺序检查：

1. 变量是否使用了正确的匈牙利前缀（`by`/`w`/`dw`/`qw`/`f`/`d`/`bo`/`sz`/`p`/`st`/`e`/`fn`/`arr`）
2. 全局变量是否有 `g_` 前缀，静态变量是否有 `s_` 前缀
3. 函数是否使用驼峰命名，以动词开头
4. 宏是否使用了正确的类型前缀（DEF_/CONST_/RET_/STA_/FLAG_）
5. 结构体是否使用 `_t` 后缀，枚举类型是否使用 `_e` 后缀，枚举值是否使用 `E_` 前缀
6. 大括号是否为 Allman 风格
7. 缩进是否使用 Tab
8. 指针 `*` 是否靠近类型
9. 是否有魔数
10. 函数是否有参数检查
11. 资源是否正确释放
12. 注释是否符合 Doxygen 格式
13. 是否使用 `stdint.h` 精确宽度类型（`uint8_t`/`uint16_t`/`uint32_t` 等）而非原生 `int`/`char`
