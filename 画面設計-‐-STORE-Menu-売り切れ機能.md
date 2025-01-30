# 担当 Android Kotlinで Reactに RealTime MQTT

![image](https://github.com/user-attachments/assets/06ccedd6-6fdd-4ca3-976c-a6501ea6b089)

# Please Click The Link - https://www.youtube.com/watch?v=n2JuFzkGT9Y

- メニューの中材料が無くなると社長がWebで売り切れ設定可能
- Handlerと Looperを活用した Main Thread UI Update
- LiveDataを活用したメニュー状態管理と売り切れ処理

※ Mosquitto 使用 - QOS1 Message 最初 1回以上伝達、一番少ないMessage量

---

(Troubleshooting)

![image](https://github.com/user-attachments/assets/e1260d98-0101-4816-a759-368d7cbb9623)

- 売り切れ機能 Projectが進む中 Reactから Androidで売り切れ処理Dataを転送する課程で Handler/Looper を使用するときJSON Parsingの問題が発生
　Data処理際Entityの間両方向関係で循環参照問題で、この問題解決のため Menu Entityから @JsonIgnoreを直列化し課程の循環参照を防止した   
- Okttp3を使って Debuggingしどこが問題か解決出来た

