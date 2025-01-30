# 担当 : Android Kotlin, React リアルタイム MQTT (Audio 含む)

- Android Tablet 注文DataをReactで転送、2個以上のメニューはPopupで確認
  (各テーブルで注文要請後メニュー状態 (isAvailable) RealTime Update)

  ※Mosquitto 사용 - QOS1 Message 最初 1回以上伝達、一番少ないMessage量
- 各店舗のIDを用いて注文表示で表示され中腹にはならない
- 注文した際アラム音 (Audio Contextを活用した Componentで forwardRefを活用)

![image](https://github.com/user-attachments/assets/9dd847b1-716f-4cab-a334-430aed582609)


# **Please Click The Link** - **https://youtu.be/BYwgC0jOrKk**


- 注文が入るとこのように表示
![주문보기 MQTT](https://github.com/user-attachments/assets/7df97213-75ae-402c-b2fe-a667568e80a3)


 # 注文際このように伝達

![image](https://github.com/user-attachments/assets/b077ab82-f673-4de1-b8ff-262888833629)

---

**React**

```javascript
useEffect(() => {
  const client = connectMqtt();
  
  client.subscribe('/b~~/c~~/orders');
  
  client.on('message', (message) => {
    if (message.action === 'newOrder') {
      processNewOrder(message);
    }
  });
}, []);
```

**Kotlin**
```kotlin
private fun sendOrder(order: Order) {
    val orderData = mapOf(
        "action" to "newOrder",
        "orderId" to order.id,
        "table" to order.table,
        "items" to order.items
    )
    
    mqttClient.publish("b~~~/c~~~/orders", orderData)
}
```
---

# 結果 Postman

![image](https://github.com/user-attachments/assets/88f772ea-4bdf-41fd-8591-569576172f2f)

