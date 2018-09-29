## class Transform
デバイスID、位置、速度、回転の情報を持ちます。  
toStringで内容全部吐き出すようになってます。デバッグの時にどうぞ  

```C#
        public class Transform
        {
            public uint deviceid = InvalidDeviceIndex;
            public Vector3 position = Vector3.zero;
            public Quaternion rotation = Quaternion.identity;
            public Vector3 velocity = Vector3.zero;
            public Vector3 angularVelocity = Vector3.zero;
        }
```
