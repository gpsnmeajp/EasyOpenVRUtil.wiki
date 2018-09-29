## GameObjectへの適用
### public void SetGameObjectLocalTransform(ref UnityEngine.GameObject obj, Transform transform)
指定されたGameObjectのローカル姿勢情報に対して、指定したTransformを適用する。  
ローカル姿勢情報のため、GameObjectの親からの位置となる。  
ルームスケールの位置情報が直接反映される。  
HMDやコントローラーなど。通常はこちらを推奨する。  

### public void SetGameObjectLocalTransformWithOffset(ref UnityEngine.GameObject obj, Transform transform, Transform transformOffset)
指定されたGameObjectのローカル姿勢情報に対して、指定したTransformを、オフセットを引いて適用する。  
ローカル姿勢情報のため、GameObjectの親からの位置となる。  
オフセットは、例えば一番最初に取得された位置情報などを適用する。  
トラッカーなど、初期位置からの相対的な位置情報が欲しい場合に使用する。

### public void SetGameObjectTransform(ref UnityEngine.GameObject obj, Transform transform)
指定されたGameObjectのワールド姿勢情報に対して、指定したTransformを適用する。  
ワールド姿勢情報のため、原点からの絶対位置・回転となる。  

### public void SetGameObjectTransformWithOffset(ref UnityEngine.GameObject obj, Transform transform, Transform transformOffset)
指定されたGameObjectのワールド姿勢情報に対して、指定したTransformを、オフセットを引いて適用する。  
ワールド姿勢情報のため、原点からの絶対位置・回転となる。  
オフセットは、例えば一番最初に取得された位置情報などを適用する。  
