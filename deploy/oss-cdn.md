# OSS + CDN

静态站点经 OSS 桶 + 阿里云 CDN 发布后白屏，多为入口文件的缓存窗口；上传顺序决定成败。

## 规则

- 入口文件（`index.html`，及 Flutter Web 的 `manifest.json`、`flutter_bootstrap.js`）必须先传、带 `Cache-Control: no-cache`；其余资源才可整包长缓存上传
- 整包上传用 `--exclude` 排除入口文件，避免长缓存覆盖入口的 no-cache 元信息
- 用户端白屏但本机请求全 200 时，先刷 CDN 边缘缓存，再核对资源可达性（`main.dart.js`、`assets/FontManifest.json`、`canvaskit.wasm` 应全 200）

## 工作流

### 1. 入口文件先传 no-cache

```bash
for f in index.html manifest.json flutter_bootstrap.js; do
  ossutil cp build/web/$f oss://<BUCKET>/$f -f --meta=Cache-Control:no-cache
done
```

### 2. 整包长缓存上传（排除入口文件）

```bash
ossutil cp build/web/ oss://<BUCKET>/ -r -f \
  --exclude "index.html" --exclude "manifest.json" --exclude "flutter_bootstrap.js" \
  --meta=Cache-Control:public,max-age=31536000
```

### 3. 上传后刷新 CDN

```bash
ossutil 提交后刷新目录，让边缘节点回源拿新版：
aliyun cdn RefreshObjectCaches --ObjectPath https://<DOMAIN>/ --ObjectType Directory
```

### 4. 白屏排查顺序

1. 刷 CDN（`RefreshObjectCaches`，Directory 刷 `/`）——边缘缓存了脏入口页时一刷就好
2. 仍白屏：浏览器控制台看第一条报错，逐个核对资源可达性
3. 排除资源问题后，再看渲染器首包（CanvasKit wasm 数 MB，弱网下白屏数秒属加载慢，不是故障）

## 常见错误

| 现象 | 原因 | 处理 |
|------|------|------|
| 部署后用户端白屏，本机 curl 全 200 | 整包先传、入口页带长缓存落地，窗口期内被 CDN 边缘节点缓存 | 按本文件顺序重排上传；已污染节点刷 CDN |
| 长缓存后改版不生效 | `main.dart.js` 等长缓存资源名不带 hash | 每次发版后刷新 CDN 目录（工作流第 3 步） |
| CDN 刷了还白 | 浏览器本地缓存 | 强刷（Ctrl+F5）确认，再查控制台 |

### 5. 证书续期回绑与审计

acme.sh 续期成功不等于 CDN 拿到新证书：续期后要跑 reloadcmd 把新证书 `SetCdnDomainSSLCertificate` 绑到 CDN。做法：

- 一张证书一个脚本（`~/.acme.sh/deploy-cdn-cert-renew-<证书>.sh`），脚本里 `DOMAINS=()` 逐条列出 CDN 上**实际用这张证书的全部域名**，续期后循环逐个重绑
- 用 `acme.sh --install-cert -d <域> --ecc ... --reloadcmd "bash <脚本>"` 把脚本挂到该证书上
- 泛域名证书盖不住裸域（`*.quanttide.com` 不含 `quanttide.com`）：裸域单独用「裸域 + 泛域」合并证书，别混进泛域清单一起绑
- 通配符证书与同名普通域名（`*.product.cloud…` 与 `product.cloud…`）脚本名要区分，别撞名互相覆盖

审计脚本（扫 `~/.acme.sh` 的证书 SAN 与回绑脚本，对 CDN 上全部域名逐个核对，缺一个就报）：

```bash
python3 - <<'PY'
import os,re,subprocess,base64,json
AD=os.path.expanduser('~/.acme.sh')
doms=[]
for page in (1,2):
    o=json.loads(subprocess.run(['aliyun','cdn','DescribeUserDomains','--PageSize','100','--PageNumber',str(page),
        '--RegionId','cn-hangzhou'],capture_output=True,text=True).stdout)
    doms+= [d['DomainName'] for d in o['Domains']['PageData']]
acme={}; cover={}
for d in os.listdir(AD):
    if not d.endswith('_ecc') or not os.path.isfile(f'{AD}/{d}/fullchain.cer'): continue
    n=d[:-4]
    out=subprocess.run(['openssl','x509','-in',f'{AD}/{d}/fullchain.cer','-noout','-ext','subjectAltName'],capture_output=True,text=True).stdout
    acme[n]=[x.strip().replace('DNS:','') for x in re.findall(r'DNS:[^,\n]+',out)]
    names=set(); conf=f'{AD}/{d}/{n}.conf'
    if os.path.isfile(conf):
        m=re.search(r"Le_ReloadCmd='__ACME_BASE64__START_([A-Za-z0-9+/=]+)__",open(conf,encoding='utf-8').read())
        if m:
            cmd=base64.b64decode(m.group(1)).decode(); f=re.search(r'([\w./~-]+\.sh)',cmd)
            if f and os.path.isfile(os.path.expanduser(f.group(1))):
                t=open(os.path.expanduser(f.group(1)),encoding='utf-8').read()
                for a in re.findall(r'[A-Za-z_]*DOMAINS?=\(([^)]*)\)',t): names|=set(a.replace('"','').split())
                for v in re.findall(r'DOMAIN="([^"]+)"',t): names.add(v)
    cover[n]=names
def hit(dom,sans):
    for s in sans:
        if s==dom: return True
        if s.startswith('*.'):
            suf=s[2:]
            if dom.endswith('.'+suf) and '.' not in dom[:-(len(suf)+1)]: return True
    return False
miss=[d for d in doms if not any(d in cover[n] for n,s in acme.items() if hit(d,s))]
print('没有自动回绑的域名:', len(miss), miss)
PY
```
