---
outline: [2, 3]
---

<!-- markdownlint-disable MD033 -->

# CA

fwnet 提供 _证书颁发机构_（CA）服务，并提供 ACME 服务。  
fwnet provides _Certificate Authority_ (CA) services and can issue certificates through ACME.

## Switch to P-384

- **acme.sh**: use `acme.sh --issue --keylength ec-384`
- **Caddy**: add `key_type p384` in `tls {}` config

## Root CA

| 证书名称 Common Name       | 证书文件 files in PEM format                  | 证书到期日 Expiration Date | 签名算法 Algorithm     | 颁发者 Issuer |
| -------------------------- | --------------------------------------------- | -------------------------- | ---------------------- | ------------- |
| **fwnet ECC Root CA 2026** | <https://fw.ac.cn/fwnet_ECC_Root_CA_2026.crt> | 2031/12/12                 | ECDSA + SHA384 + P-384 | fwnet         |
| **fwnet ECDSA Root CA 2**  | <https://fw.ac.cn/fwnet_ECDSA_Root_CA_2.crt>  | 2030/06/07                 | ECDSA + SHA384 + P-256 | fwnet         |

### fwnet ECC Root CA 2026 <Badge text="✨ Latest" type="important" />

fwnet 的第三个 Root CA，将密钥算法改为 secp384r1 (P-384) 以确保安全性。

```bash
sudo wget -P /usr/local/share/ca-certificates https://fw.ac.cn/fwnet_ECC_Root_CA_2026.crt
sudo update-ca-certificates
```

### fwnet ECDSA Root CA 2

fwnet 的第二个 Root CA，弥补了一些 fwnet ECDSA Root CA 1 的缺陷。

~~为了在过渡期内使客户端平滑兼容，部分颁发点对 fwnet ECDSA Root CA 1 进行了交叉签名。~~ <Badge text="⏱️ 已过时" type="danger" />  

> [!CAUTION]
> 此证书使用 P-256 签名，如今业界普遍认为 P-256 的安全性下降，所以请尽快迁移至使用 P-384 签名的根证书。

::: details

```bash
# 在一些 Linux 发行版上安装 / Install on some Linux distributions
sudo wget -P /usr/local/share/ca-certificates https://fw.ac.cn/fwnet_ECDSA_Root_CA_2.crt
sudo update-ca-certificates
```

:::

## ACME

### SerinaNya TLS CA 2026  <Badge text="👍 建议使用" type="tip" />

- **ACME Directory**  
  `https://serinanya.cn/acme/tls-ca-2026/directory`

- **Root CA**  
  fwnet ECC Root CA 2026

- **有效期 Lifespan**  
  45 days

- **签名算法 Algorithm**  
  ECDSA + SHA384

- **✅ IP 证书**

### SerinaNya TLS CA 2026 90days

- **ACME Directory**  
  `https://serinanya.cn/acme/tls-ca-2026.90d/directory`

- **Root CA**  
  fwnet ECC Root CA 2026

- **有效期 Lifespan**  
  90 days

- **签名算法 Algorithm**  
  ECDSA + SHA384

- **✅ IP 证书**  

### SerinaNya TLS Issuing CA 1 <Badge text="⚠️ Unsafe" type="caution" />

> [!CAUTION] 安全性下降
> 此证书采用 P-256 签名，目前业界普遍认为其安全性下降。不建议继续使用。

- **ACME Directory**  
  `https://serinanya.cn/acme/fwnet`

- **Root CA**  
  fwnet ECDSA Root CA 2

- **有效期 Lifespan**  
  90 days

- **签名算法 Algorithm**  
  ECDSA + SHA384

- **✅ IP 证书**  
