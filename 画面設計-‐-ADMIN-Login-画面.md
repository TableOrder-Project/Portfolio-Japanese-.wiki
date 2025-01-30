# 担当 : Login 権限 - 核心保安機能 Spring Boot

- Spring Security & JWT

   Filter Chain 規範の保安処理でJWT Token使用者認証及び

   BCryptPasswordEncoder でPW暗号化

- 権限管理

   Enumを使用し管理者・社長権限を区分及びAPI End Point接近制御,   

   checkAdminAuth MethodでToken規範権限検証処理

- Token管理

   TokenMapperを使用したToken CRUD処理と JWT claimに情報を含み、Logoutする際DBでToken即時削除

- 保安強化

   Logoutする際Cookie満了処理及びToken検証失敗すれば接近遮断

**管理者 Login**
![管理者 Login](https://github.com/user-attachments/assets/04a583eb-be1d-44fa-ab98-4c07221258b9)

**店舗社長ログイン**
![顧客(社長) Login](https://github.com/user-attachments/assets/bf791b41-6677-40e7-95fb-cddd42a24289)
- Login後店舗選択で複数の店舗使用可能（End Pointを互い違い設定）

   理由: 一人が多くの店舗を持てるのでこのように設定

---

![image](https://github.com/user-attachments/assets/56d2560e-2e49-4cc8-8c9f-0b5a71a4577d)


