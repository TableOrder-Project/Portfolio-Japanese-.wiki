# 担当: 管理者お知らせPage CRUD Spring Boot , React , RealTime MQTT 

# Notice 
- お知らせ生成 createNotice()
- お知らせ照会 fetchNotices()
- お知らせ修正 updateNotice()
- お知らせ削除 deleteNotice()

**※MQTT Mosquitto 使用 - QOS1 Message 最初 1回以上伝達、一番少ないMessage量**

---

- Service 使用
  特定お知らせ照会Method修正及び削除作業前、該当IDのお知らせが存在するのかを検討

- Authorization String authHeaderを通じて管理者が直接修正及び削除出来るように構成 

- End-Point가 /notice/list.doでお知らせ及び点検内容を確認出来るようList構成 

- Troubleshooting
  MQTT 2個中1個は他の部分を伝達しているが使用していない/お知らせ伝達用 

**管理者お知らせ作成**
![お知らせMQTT 再修正](https://github.com/user-attachments/assets/5b290b49-d250-49bd-8662-70edb9ad7655)
![image](https://github.com/user-attachments/assets/6a6d4f35-abe0-4fb3-8fd6-bb952a3acd67)

---

![image](https://github.com/user-attachments/assets/3bfcbfcc-5e13-42ee-83b4-ae45ddd5e99b)

**お知らせCRUD及び修正・削除祭社長（顧客）の画面に即時反映**