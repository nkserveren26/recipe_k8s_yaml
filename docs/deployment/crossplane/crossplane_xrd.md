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
Composite Resource の外枠を定義するのが Composite Resource Definition。
ここで、Composite Resource の以下を定義する。
　Composite Resource を作成する API
　　APIパス
　　　/apis/以下のパス名を定義する
　　　XRD で定義する XR のAPIパスは以下の様になる
　　　　/apis/`spec.group`/`spec.versions[].name`
　　APIで受け取るパラメータ
　Composite Resource 名

metadata.name
　XRD 自体の名前
　このフィールドに指定する値は、`spec.names.plural`.`spec.group` にする必要がある

spec.group：APIグループ名
spec.versions 以下で API の中身を定義する。
　ここには、バージョン別にAPIの中身を定義可能
spec.versions[].name：APIバージョン



Composite Resource 名は以下で定義する。
　spec.names
　　kind：XRを作成するときに指定するKind名
　　plural：Kubernetes API で使うリソース名の複数形

なお、spec.group と spec.names は変更不可。
変更したい場合は XRD を再作成する必要がある。
　

APIで受け取るパラメータは schema.openAPIV3Schema.properties.spec.properties 以下で定義する。
　　API内での指定が必須のパラメータにする場合、requierd に対象パラメータを指定する

```yaml
apiVersion: apiextensions.crossplane.io/v2
kind: CompositeResourceDefinition
metadata:
  name: s3buckets.example.org
spec:
  group: example.org
  names:
    kind: XS3Bucket
    plural: s3buckets
  versions:
  - name: v1alpha1
    served: true
    referenceable: true
    schema:
      openAPIV3Schema: 
        type: object
        properties:
          spec:
            type: object
            properties:
              parameters:
                type: object
                properties:
                  bucketName:
                    type: string
                required:
                - bucketName
            required:
            - parameters
```

Composite Resource  apiVersion や、Composition の `spec.compositeTypeRef.apiVersion` に、XRD で定義した API バージョン（`spec.group/versions.name`）を指定する。
こうすることで、XR と Composition と XRD が紐づけられ、XR を作成した際、XRD で定義した API が実行され、この API に紐づく Composition が呼び出されてリソースが作られる。
　上記 CRD の場合、API バージョンは `example.org/v1alpha1` である

上記 CRD を Kubernetes に適用後、XRD が作成されたことを確認。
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
XR は XRD で定義した API を実行することで作成される。
API の実行は、XR のマニフェスト経由で行う。
XR のマニフェストを作成。
apiVersion に、XRD で定義した、この XR を作成する API のパスを指定
spec.crossplane.compositionRef に、使用する Compositon を指定。
spec.crossplane.parameters.bucketName に、作成するバケットの名前を指定する。

```yaml
apiVersion: s3buckets.example.org/v1alpha1
kind: XS3Bucket
metadata:
  name: my-s3-bucket
  namespace: default
spec:
  crossplane:
    compositionRef:
      name: composition-s3-sample
  parameters:
    bucketName: my-sample-bucket-kn1130
```

上記 XR を Kubernetes に適用しようとすると以下のエラーが出て失敗。
・エラー
```bash
error: resource mapping not found for name: "my-s3-bucket" namespace: "default" from "xr-sample-bucket.yaml": no matches for kind "XS3Bucket" in version "s3buckets.example.org/v1alpha1"
ensure CRDs are installed first
```

XR で指定する apiVersionが間違えていたことが原因。
　誤：s3buckets.example.org/v1alpha1
　正：example.org/v1alpha1

apiVersionを修正して再度 XR を Kubernetes に適用
```bash
kubectl apply -f xr-sample-bucket.yaml
```

XR は作成されたが S3 バケットは作成されていないことを確認。
kubectl describe コマンドで XR リソースの詳細情報を確認したところ、以下のエラーが出ていることを確認。
```
referenced composition is not compatible with this composite resource
```

Composition を確認したところ、spec.compositeTypeRef.apiVersion に指定した XR の API Path が間違っていた（Compositon の方も間違った Path を指定していた）。
このフィールドは Immutable で変更不可なので、一旦 Compostion を削除し、再作成で対応。

Composition を削除。
```bash
norio@kubenode:~$ kubectl delete composition composition-s3-sample
composition.apiextensions.crossplane.io "composition-s3-sample" deleted
```

apiVersion を修正した Composition を再作成。
```bash
norio@kubenode:~/crossplane_s3$ kubectl apply -f composition-sample-bucket.yaml 
composition.apiextensions.crossplane.io/composition-s3-sample created
```

XR を再度確認し、SYNCED と READY が True になっていることを確認。
```bash
norio@kubenode:~/crossplane_s3$ kubectl get xs3bucket
NAME           SYNCED   READY   COMPOSITION             AGE
my-s3-bucket   True     True    composition-s3-sample   32h
```

AWS コンソール画面にて、S3 バケットが作成されていることを確認。
　バケット名は XR で指定した名前となっている。
![alt text](image-1.png)