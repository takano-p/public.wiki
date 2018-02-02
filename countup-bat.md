```def.h
#pragma once
#define BUILD_COUNT 1
```
```
...
#include "def.h"
(...)
static const int BUILD_VERSION = BUILD_COUNT ;
(...)
```

``` countup.bat
@echo off
for /f "tokens=3" %%a in (%1) do set /a i=%%a+1
echo #pragma once> %1
echo #define BUILD_VERSION %i% >> %1
```

