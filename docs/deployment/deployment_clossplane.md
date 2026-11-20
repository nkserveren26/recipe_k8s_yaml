# Crossplane 構築メモ

## Helm  インストール

```bash
$ curl https://raw.githubusercontent.com/helm/helm/master/scripts/get-helm-3 | bash
```

Helm がインストールされたか確認。
```bash
$ helm version
version.BuildInfo{Version:"v3.22.1", GitCommit:"d6c1a0e4027caa6abc7892e7ea9f0cda7447baa3", GitTreeState:"clean", GoVersion:"go1.26.9"}
```


Enable the Crossplane Helm Chart repository
```bash
$ helm repo add \
crossplane-stable https://charts.crossplane.io/stable
```

## Crossplane インストール

Install the Crossplane components
```bash
$ helm install crossplane \
crossplane-stable/crossplane \
--namespace crossplane-system
```


Verify Crossplane installed with kubectl get pods.
```bash
$ kubectl get pods -n crossplane-system
NAME                                       READY   STATUS    RESTARTS   AGE
crossplane-795794dd85-hnk62                1/1     Running   0          5m26s
crossplane-rbac-manager-8694755987-jr9ln   1/1     Running   0          5m26s
```

Crossplaneのバージョン確認。
```bash
helm list -n crossplane-system
NAME      	NAMESPACE        	REVISION	UPDATED                                	STATUS  	CHART           	APP VERSION
crossplane	crossplane-system	1       	2026-11-13 07:20:51.870899356 +0900 JST	deployed	crossplane-2.4.3	2.4.3
```

## AWS Provider インストール

AWS Provider インストール用マニフェストを作成。
```yaml
apiVersion: pkg.crossplane.io/v1
kind: Provider
metadata:
  name: crossplane-contrib-provider-aws-s3-s3
spec:
  package: xpkg.crossplane.io/crossplane-contrib/provider-aws-s3:v2.9.0
  ignoreCrossplaneConstraints: false
  packagePullPolicy: IfNotPresent
  revisionActivationPolicy: Automatic
  revisionHistoryLimit: 1
  skipDependencyResolution: false

```

AWS Provider 用マニフェストを Kubernetes に適用。
```bash
kubectl apply -f provider-aws.yaml
```

2 つの Provider が起動していることを確認。
S3 Provider は、2つ目のプロバイダーである「crossplane-contrib-provider-family-aws」をインストールする。  
この Provider は、すべての AWS ファミリープロバイダーにわたる AWS への認証を管理する。
```bash
$ kubectl get provider
NAME                                     INSTALLED   HEALTHY   PACKAGE                                                            AGE
crossplane-contrib-provider-aws-s3-s3    True        True      xpkg.crossplane.io/crossplane-contrib/provider-aws-s3:v2.9.0       15h
crossplane-contrib-provider-family-aws   True        True      xpkg.crossplane.io/crossplane-contrib/provider-family-aws:v2.9.0   15h
```

## AWS 認証設定
Crossplaneで使う用にアクセスキーを作成。

作成したアクセスキーをテキストファイルに保存。

```
[default]
aws_access_key_id = 
aws_secret_access_key = 
```

アクセスキーを格納する Secret を作成。
```bash
kubectl create secret generic aws-secret \
  --namespace=crossplane-system \
  --from-file=creds=./credential.ini
```

ClusterProviderConfigの作成。
このリソースに、AWS認証情報をどこから読み込むかを設定する。
```yaml
apiVersion: aws.m.upbound.io/v1beta1
kind: ClusterProviderConfig
metadata:
  name: default
spec:
  credentials:
    source: Secret
    secretRef:
      namespace: crossplane-system
      name: aws-secret
      key: creds
```

```bash
kubectl apply -f provider-aws-config.yaml
```


S3 Bucket を作成する。
S3 Bucket を作成する Managed Resource は以下。
```yaml
apiVersion: s3.aws.m.upbound.io/v1beta1
kind: Bucket
metadata:
  namespace: default
  generateName: crossplane-bucket-
spec:
  forProvider:
    region: us-east-2
```

上記 Managed Resource のマニフェストを適用。
```bash
kubectl create -f https://docs.crossplane.io/latest/manifests/get-started/managed-resources/bucket.yaml
```

S3 Bucket の Managed Resource が作成されていることを確認。
```bash
$ kubectl get bucket
NAME                      SYNCED   READY   EXTERNAL-NAME             AGE
crossplane-bucket-vc5cl   True     False   crossplane-bucket-vc5cl   10s
```

AWS コンソール上で S3 Bucket が作成されていることを確認。
![alt text](image-1.png)


## 参考資料
https://docs.crossplane.io/latest/packages/providers/