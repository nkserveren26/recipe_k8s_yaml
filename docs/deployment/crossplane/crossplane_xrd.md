## Composition Function のインストール
Crossplane v2 では、Composition Function を使用して Composite Resource を作成する。
そのため、Composite Resource を通して各パブリッククラウドのリソースを含む Kubernetes リソースを作成するには、Composition Function をインストールする必要がある。

以下の yaml は、yaml ベースで定義した Composite Resource をインプットとして受け取り、Crossplane に渡す役割を担う patch and transform の Function。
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
