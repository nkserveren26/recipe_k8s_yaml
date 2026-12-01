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



XRD が作成されたことを確認。
　ESTABLISHED が True であればOK.
```bash
$ kubectl get xrd
NAME                    ESTABLISHED   OFFERED   AGE
s3buckets.example.org   True                    7m1s
```


## Composition の作成
Composite Resource の実装部分を担うのが Composition である。
Composition 内で Composite Resource、つまり Managed Resource を定義していく。
spec.compositeTypeRef で、Compostion に対応する Composition Resource Definition を指定する。
　apiVersion で、対象の Composition Resource Definition のAPI パスを指定
　kind で、対象の Composition Resource Definition で定義した kind を指定

mode は Pipeline を指定。
pipeline 配下で Managed Resource を定義していく。
　functionRef で、この Composition で使用する Composition Function を指定
　input 以下に、Managed Resource を定義していく
　　patch-and-transform Function を使用する場合、kind に Resource を指定
　　resources 配下に Managed Resource を実装
　　　yaml 形式で記載する
　　　patches 部分で、API 経由で受け取るパラメータの値と、Managed Resource のパラメータを紐づける

```yaml
apiVersion: apiextensions.crossplane.io/v1
kind: Composition
metadata:
  name: composition-s3-sample
  labels:
    crossplane.io/xrd: xs3bucket.s3bucket.example.org
    provider: aws
spec:
  compositeTypeRef: 
    apiVersion: s3buckets.example.org/v1alpha1
    kind: XS3Bucket
  mode: Pipeline
  pipeline:
    - step: patch-and-transform
      functionRef:
        name: function-patch-and-transform
      input:
        apiVersion: pt.fn.crossplane.io/v1beta1
        kind: Resources
        resources:
          - name: s3bucket
            base:
              apiVersion: s3.aws.m.upbound.io/v1beta1
              kind: Bucket
              spec:
                forProvider:
                  region: ap-northeast-1
            patches:
              - type: FromCompositeFieldPath
                fromFieldPath: spec.parameters.bucketName
                toFieldPath: metadata.annotations[crossplane.io/external-name]
```

Composition を Kubernetes クラスターに適用
```bash
$ kubectl apply -f composition-sample-bucket.yaml 
composition.apiextensions.crossplane.io/composition-s3-sample created
norio@kubenode:~/crossplane_s3$ 
```

Composition が作成されたことを確認。
```bash
$ kubectl get composition
NAME                    XR-KIND     XR-APIVERSION                    AGE
composition-s3-sample   XS3Bucket   s3buckets.example.org/v1alpha1   19s
```


## XR経由でS3バケットを作れるか確認

・エラー
```bash
error: resource mapping not found for name: "my-s3-bucket" namespace: "default" from "xr-sample-bucket.yaml": no matches for kind "XS3Bucket" in version "s3buckets.example.org/v1alpha1"
ensure CRDs are installed first
```

XR で指定する apiVersionが間違えていたことが原因。
　誤：s3buckets.example.org/v1alpha1
　正：example.org/v1alpha1