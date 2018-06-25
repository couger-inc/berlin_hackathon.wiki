アプリとサーバーとの通信は、[Protocol Buffers](https://developers.google.com/protocol-buffers/) を使用する。


## アプリからサーバーへの送信データ形式

```js
{
  images: [
    {
      label: "orange",
      bbox: {
        x: 0,
        y: 0,
        width: 0,
        height: 0
      },
      confidence: 70
    }
  ],
  message: "Test",
  emotions: [
    {
      type: 6,
      value: 80
    }
  ]
}
```

* images[]<br/>
物体認識情報の配列。認識した情報には次の情報が含まれます。
    * label<br/>
[物体認識リストの物体ラベル](https://github.com/couger-inc/berlin_hackathon/wiki#%E7%89%A9%E4%BD%93%E8%AA%8D%E8%AD%98%E3%83%AA%E3%82%B9%E3%83%88)
    * bbox<br/>
物体を認識した矩形情報（X座標、Y座標、幅、高さ）  
    * confidence<br/>
物体の認識率を0～100で表す
* message<br/>
認識した音声をテキストにした値
* emotions[]<br/>
情動情報の配列。情動情報には次の情報が含まれます。
    * type<br/>
[情動リストのID](https://github.com/couger-inc/berlin_hackathon/wiki#%E6%83%85%E5%8B%95%E3%83%AA%E3%82%B9%E3%83%88)
    * value<br/>
情動の度合いを0～100で表す


## サーバーからアプリへの送信データ形式

```js
{
  actions: [
    {
      type: 20,
      args: ['2']
    },
    {
      type: 0,
      args: ['12']
    }
  ]
}
```

* actions[]<br/>
アクションの配列。アクションの種類、パラメータの詳細については、[こちら](https://github.com/couger-inc/berlin_hackathon/wiki#%E3%82%A2%E3%82%AF%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%AA%E3%82%B9%E3%83%88)を参照してください。
アクションには次の情報が含まれます。
    * type<br/>
[アクションリストのID](https://github.com/couger-inc/berlin_hackathon/wiki#%E3%82%A2%E3%82%AF%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%AA%E3%82%B9%E3%83%88)
    * args[]<br/>
各アクションのパラメータ