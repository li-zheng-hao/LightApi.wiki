# EfCore

## 使用雪花id作为主键

```c#
public class Model:EfEntity<long>
{

}
```

引入需要使用的雪花算法库，然后自己手动设置id值
