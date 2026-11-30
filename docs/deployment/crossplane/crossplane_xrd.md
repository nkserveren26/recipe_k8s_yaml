## Composition Function のインストール
Crossplane v2では、Composition Functionを使用してComposite Resource（XR）からManaged Resource（MR）などのKubernetesリソースを構成する。

Composition Functionは、CrossplaneからXRやCompositionに関する情報を受け取り、作成・更新するリソースのDesired State（望ましい状態）を生成してCrossplaneに返す役割を担う。

今回は、YAML形式でManaged Resourceを定義し、XRのパラメータを反映させることができる function-patch-and-transform をインストールする。

以下はFunctionをインストールするためのマニフェスト。

```yaml
apiVersion: pkg.crossplane.io/v1
kind: Function
metadata:
  name: function-patch-and-transform
spec:
  package: xpkg.crossplane.io/crossplane-contrib/function-patch-and-transform:v0.8.2
```

上記 yaml を Kubernetes 環境に適用。
```bash
kubectl apply -f patch-and-transform-function.yaml
```

適用後、Function がインストールされたことを確認。
```bash
kubectl get functions
```



## Composition Resource Definition の作成
Composite Resource を利用するための API をここで定義。

## Composition の作成
ここで Composition Resource の具体的な中身を実装していく。
