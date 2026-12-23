# kekee-gradle-demo

Spring Boot 2.5.1 + Gradle demo（Java 11）：Spring Web / JDBC / MongoDB / Redis / Magic-API / Springfox Swagger。

## 运行前配置

数据库与 MongoDB 凭证不再硬编码在 `application.properties` 里，启动前通过环境变量注入：

| 环境变量 | 说明 | 默认值 |
| --- | --- | --- |
| `DB_USERNAME` | MySQL 用户名 | `root` |
| `DB_PASSWORD` | MySQL 密码 | 无（必填） |
| `MONGO_USERNAME` | MongoDB 用户名 | `root` |
| `MONGO_PASSWORD` | MongoDB 密码 | 无（必填） |

示例（macOS / Linux）：

```bash
export DB_PASSWORD='your-mysql-password'
export MONGO_PASSWORD='your-mongo-password'
./gradlew bootRun
```

服务默认端口 `8848`，示例接口：`GET /user/helloWorld`、`GET /user/getUserInfo?UserName=xxx`。

> 注意：旧版本曾把本地开发密码写进仓库历史。合并本改动后，如该密码仍在任何环境使用，请轮换它；仅删除当前文件中的明文并不能清除 Git 历史。
