アプリとサーバーとの通信は、[Protocol Buffers](https://developers.google.com/protocol-buffers/) を使用する。
To communicate between the application and the server, we use [Protocol Buffers](https://developers.google.com/protocol-buffers/).

## Data transmission format from application to server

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
Array of object recognition information. Recognized information includes the following information.
    * label<br/>
[Object label of object recognition list](https://github.com/couger-inc/berlin_hackathon/wiki#%E7%89%A9%E4%BD%93%E8%AA%8D%E8%AD%98%E3%83%AA%E3%82%B9%E3%83%88)
    * bbox<br/>
Rectangle information (X coordinate, Y coordinate, width, height) that recognized the object  
    * confidence<br/>
The recognition rate of the object is represented by 0 to 100
* message<br/>
Value of recognized speech as text.
* emotions[]<br/>
Array of emotional information. The emotion information includes the following information.
    * type<br/>
[emotion list ID](https://github.com/couger-inc/berlin_hackathon/wiki#%E6%83%85%E5%8B%95%E3%83%AA%E3%82%B9%E3%83%88)
    * value<br/>
Represent the degree of emotion from 0 to 100.


## Transmission data format from server to application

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
Array of actions. For details about the type of action and parameters, you can find more [here](https://github.com/couger-inc/berlin_hackathon/wiki#%E3%82%A2%E3%82%AF%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%AA%E3%82%B9%E3%83%88).
The action contains the following information:
    * type<br/>
[Action list ID](https://github.com/couger-inc/berlin_hackathon/wiki#%E3%82%A2%E3%82%AF%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%AA%E3%82%B9%E3%83%88)
    * args[]<br/>
Parameters for each action