### 账户信息查询请求体中FIX tag 1 的值如何获得?(举例都为JAVA 代码)

步骤1：定义一个以毫秒为单位的当前时间的时间戳（tonce）

步骤2：定义一个字符串“method=getForwardsAccountInfo&params=”

步骤3：将时间戳，访问密匙 (Access Key)和定义的字符串按照先后顺序拼接起来成一个新的字符串（params）

步骤4：将拼接起来的字符串与秘密秘钥通过HMAC 生成哈希签名, 使用 sha1 作为哈希算法.(hash)

步骤5：将哈希过的字符串与访问秘钥链接。(userpass)

步骤6：将链接后的的字符串转换成64位的数据，前面加上Basic组成新的字符串。(basicAuth)

步骤7：Tag 8000 的值就是字符串 “时间戳（tonce）：64为的字符串(basicAuth)”


##### JAVA 示例代码： 

public class GenAccountString {

    private String bytArrayToHex(byte[] a) {
        StringBuilder sb = new StringBuilder();
        for (byte b : a){
            sb.append(String.format("%02x", b & 0xff));
        }
        return sb.toString();
    }

    private String getSignature(String data, String key) throws NoSuchAlgorithmException, InvalidKeyException {

        // get an hmac_sha1 key from the raw key bytes
        SecretKeySpec signingKey = new SecretKeySpec(key.getBytes(), "HmacSHA1");

        // get an hmac_sha1 Mac instance and initialize with the signing key
        Mac mac = Mac.getInstance("HmacSHA1");
        mac.init(signingKey);

        // compute the hmac on input data bytes
        byte[] rawHmac = mac.doFinal(data.getBytes());

        return bytArrayToHex(rawHmac);
    }

    public String getAccountString(String accesskey, String secretkey ) throws InvalidKeyException, NoSuchAlgorithmException
    {
        String methodstr = "method=getForwardsAccountInfo&params=";
        String tonce = "" + (System.currentTimeMillis() * 1000);
        String params = "tonce=" + tonce.toString() + "&accesskey=" + accesskey + "&requestmethod=post&id=1&" + methodstr;

        String hash = getSignature(params, secretkey);
        String userpass = accesskey + ":" + hash;
        String basicAuth = "Basic " + DatatypeConverter.printBase64Binary(userpass.getBytes());

        return String.format("%s:%s", tonce, basicAuth);
    }
}

Notice: BTCC PRO EXCHANGE FIX 协议主要参考FIX 4.4 协议，其中也有一些自定义的方法比如账户信息查询方法。用户需要在标准FIX 44.xml中加入BTCC 需要的自定义的内容。

可以参考BTCC的自定义[FIX 4.4xml](https://github.com/wenqingyu/btcc-pro-exchange-fix-client/blob/master/data/selfFIX44.xml)文件.