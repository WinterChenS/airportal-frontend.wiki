## ssl证书放入minio

存放位置(容器外)：`/docker/minio/config/certs/` 下:

```bash
/docker/minio/config/certs/private.key
/docker/minio/config/certs/public.crt
```

对应容器内：

```bash
/root/.minio/certs/private.key
/root/.minio/certs/public.crt
```

然后重启minio

## JVM添加证书信任：

### 1.先查看证书列表：

```bash
cd $JAVA_HOME/lib/security
keytool -list -keystore cacerts
```

> 密钥存储库的默认密码是:`changeit`
对于 java8或更低版本使用命令,`cd $JAVA_HOME/jre/lib/security`
> 

### 2.**在密钥存储库中导入证书之前，对密钥存储库进行备份**

```bash
sudo cp cacerts cacerts.bak
```

### 3.**在密钥存储库中导入下载的证书**

证书可以从浏览器进行下载

![Untitled](https://user-images.githubusercontent.com/15863367/176805586-5c2de7c1-ba9a-458e-a17b-70cce7867629.png)


```yaml
sudo keytool -importcert -alias <证书别名> -file <导入的证书路径> -keystore cacerts
```

### 4.**检查证书是否存储在密钥存储库中**

```yaml
sudo keytool -list -keystore cacerts -alias <证书别名>
```

### 5. 重启服务

因为证书是静态加载的，所以需要重启java服务才可以加载到新的证书