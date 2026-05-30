# MiniClinic 社區診所掛號系統

一個以 Spring Boot 實作的社區診所掛號系統，支援醫師登入、病患掛號、掛號狀態管理等功能。

## 線上 Demo

https://miniclinic-你的帳號.onrender.com
*(請在部署成功後，將「你的帳號」替換成實際的網址)*

## 技術棧

- Java 17
- Spring Boot 3.x
- Spring Data JPA
- Thymeleaf
- SQLite（開發）/ PostgreSQL（部署）
- BCrypt（密碼雜湊）

## 功能清單

- 醫師登入 / 登出
- 醫師個人 Dashboard
- 病患資料管理（CRUD）
- 線上掛號功能
- 掛號狀態變更（booked / completed / cancelled）
- RESTful API（支援第三方整合）
- 統計摘要 API

## 本機執行

```bash
git clone https://github.com/你的帳號/miniclinic.git
cd miniclinic
./mvnw spring-boot:run
```

開啟瀏覽器訪問 http://localhost:8080

預設醫師帳密：
- D001 / pass1234
- D002 / pass1234
- （其他醫師密碼均為 pass1234）

## 作者

2026 年 Java 程式設計課程作業

## 聲明
所有病患資料均為虛構，僅供教學使用。