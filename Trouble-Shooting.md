### How to get value in FIX tag 1 for account info request?

Step1: Generating a tonce in current timestamp in ms unit. 

`String tonce = "" + (System.currentTimeMillis() * 1000);`

Step2: Creating a method string:

`String methodstr = "method=getForwardsAccountInfo&params=";`

Step3: Concatenate time tonce, Access Key and Method String in the order below (Follow the exact order please).

`String params = "tonce=" + tonce.toString() + "&accesskey=" + accesskey + "&requestmethod=post&id=1&" + methodstr;`

Step4: Generating hash with params above and your secretkey trough getSignature(params, secretkey) method.

`String hash = getSignature(params, secretkey);`

    `private String getSignature(String data, String key) throws NoSuchAlgorithmException, InvalidKeyException {`

        `// get an hmac_sha1 key from the raw key bytes`
        `SecretKeySpec signingKey = new SecretKeySpec(key.getBytes(), "HmacSHA1");`

        `// get an hmac_sha1 Mac instance and initialize with the signing key`
        `Mac mac = Mac.getInstance("HmacSHA1");`
        `mac.init(signingKey);`

        `// compute the hmac on input data bytes`
        `byte[] rawHmac = mac.doFinal(data.getBytes());`

        `return bytArrayToHex(rawHmac);`
    `}`


Step5: Catenate hash and accesskey.

`String userpass = accesskey + ":" + hash;`

Step6: add "Basic" with userpass in 64 bit dataType, and get ready to send.

`String basicAuth = "Basic " + DatatypeConverter.printBase64Binary(userpass.getBytes());`


Step7: add tonce and basicAuth together, this is the String you need for tag 1 value.

`return String.format("%s:%s", tonce, basicAuth);`



#### Complete Sample Code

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

Notice: BTCC PRO EXCHANGE FIX protocol is implementation of FIX 4.4 protocol, there are few customised methods included, check [FIX 4.4.xml](https://github.com/wenqingyu/btcc-pro-exchange-fix-client/blob/master/data/selfFIX44.xml) for these customised contents. 
