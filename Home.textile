# INEX 行情、交易API
* 接口说明
* 签名规范
* API Reference

## 1、接口说明
http://api.fml.one/api_v2/

## 2、签名规范
签名生成的通用步骤如下：

第一步，设所有发送或者接收到的数据为集合M，将集合M内非空参数值的参数按照参数名ASCII码从小到大排序（字典序），使用URL键值对的格式（即key1=value1&key2=value2…）拼接成字符串stringA。

特别注意以下重要规则：

1. ◆ 参数名ASCII码从小到大排序（字典序）；
1. ◆ 如果参数的值为空不参与签名；
1. ◆ 参数名区分大小写；
1. ◆ 传送的sign参数不参与签名，将生成的签名与该sign值作校验。
第二步，在stringA最后拼接上key得到stringSignTemp字符串，并对stringSignTemp进行加密运算，再将得到的字符串所有字符转换为大写，得到sign值signValue。

◆ key：密钥

举例：

假设传送的参数如下：

app_key：379167147529601024

pair_id:12

nonce_str：ibuaiVcKdpRxkhJA

第一步：对参数按照key=value的格式，并按照参数名ASCII字典序排序如下：

stringA="api_key=379167147529601024&pair_id=12&nonce_str=ibuaiVcKdpRxkhJA";

第二步：拼接API密钥：

stringSignTemp=stringA+"&key=JBWTupkTxoxeE1xGH58k9AWRAE3EDbST" //注：key为密钥secret_key

sign=strtoupper(hash_hmac('sha256', stringSignTemp, key)) //注：HMAC-SHA256签名方式

最终得到最终发送的数据：

`
{
    "api_key": "379167147529601024",
    "nonce_str": "7FdcmsIbvRtLJ5xN",
    "pair_id": "12",
    "sign": "18E0B2015B90AD7B24120F4F6626AFA04810F796C4DCE7202E4DAA692A9F04A7"
}
`

Inex API接口协议中包含字段nonce_str，主要保证签名不可预测，随机数固定为16位

## 3、API Reference

