In order to request data from the PegelAlarm servers, you will have to pass your personal authentication token as HTTP-Header named 'X-AUTH-TOKEN'. This page describes how to calculate that authentication token based on your API-key. See our [[Login and apiKey creation]] page to learn how to receive the API-key.

**Attention:** The authentication token is not your apiKey.
 
## HTTP Request (Java)
```Java
...
String authenticationToken = SecurityService.generateAuthToken(apiKey, username);
...
httpRequest.addHeader("X-AUTH-TOKEN", authenticationToken);
...
```

## Calculation of an authentication-token

You can use one of the following implementations to calculate an authentication-token in different programming languages. In order to verify if your code is working correctly, please use the following test-credentials and the test-authentication-token compare it against yours.

**Test input**
```Java
test_username = 'john_doe'
test_apikey = '2478ef3d-9c43-4331-b2cb-b2301d7d4a37'
```

**Test output**
```Java
test_authentication_token = 'MjQ3OGVmM2QtOWM0My00MzMxLWIyY2ItYjIzMDFkN2Q0YTM3.lhknysjALdjyz2NM7ZUAM/2uZVVF28U1P8ajVSuZ4KI='
```
This test authentication token is just to verify your token-generation code. It is not working when used against our API.

### Plain Java (tested on OpenJDK 17.0.5)
```Java
import java.util.Base64;
import java.security.InvalidKeyException;
import java.security.NoSuchAlgorithmException;
import javax.crypto.Mac;
import javax.crypto.spec.SecretKeySpec;


public class SecurityService {

    public static String generateAuthToken(String apiKey, String username) {
        String apiKeyEncodedBase64 = Base64.getEncoder().encodeToString(apiKey.getBytes());
        String hmacEncodedBase64 = Base64.getEncoder().encodeToString(createHMAC(username, apiKey));
        return apiKeyEncodedBase64 + "." + hmacEncodedBase64;
    }

    private static byte[] createHMAC(String message, String secret){
        try {
            final String HMAC_ALGO = "HmacSHA256";
            Mac hmac = Mac.getInstance(HMAC_ALGO);
            hmac.init(new SecretKeySpec(secret.getBytes(), HMAC_ALGO));
            return hmac.doFinal(message.getBytes());
        } catch (NoSuchAlgorithmException | InvalidKeyException e) {
            e.printStackTrace();
        }
        return null;
    }
	
	
    public static void main(String[] args) {		
        String username = "your_username";
        String apiKey = "your_apikey_from_login_request";

        String authenticationToken = generateAuthToken(apiKey, username);
        System.out.println("AuthToken: " + authenticationToken);		
    }
}
```

### Android Java
```Java
import android.util.Base64;
import java.security.InvalidKeyException;
import java.security.NoSuchAlgorithmException;
import javax.crypto.Mac;
import javax.crypto.spec.SecretKeySpec;

public class SecurityService {

    public static String generateAuthToken(String apiKey, String username) {
        String apiKeyEncodedBase64 = Base64.encodeToString(apiKey.getBytes(), Base64.NO_WRAP);
        String hmacEncodedBase64 = Base64.encodeToString(createHMAC(username, apiKey), Base64.NO_WRAP);
        return apiKeyEncodedBase64 + "." + hmacEncodedBase64;
    }

    private static byte[] createHMAC(String message, String secret){
        try {
            final String HMAC_ALGO = "HmacSHA256";
            Mac hmac = Mac.getInstance(HMAC_ALGO);
            hmac.init(new SecretKeySpec(secret.getBytes(), HMAC_ALGO));
            return hmac.doFinal(message.getBytes());
        } catch (NoSuchAlgorithmException | InvalidKeyException e) {
            e.printStackTrace();
        }
        return null;
    }


    public static void main(String[] args) {		
        String username = "your_username";
	String apiKey = "your_apikey_from_login_request";

	String authenticationToken = generateAuthToken(apiKey, username);
	System.out.println("AuthToken: " + authenticationToken);		
    }
}
```


### Python

```Python
import hmac
import hashlib
import base64

def generateAuthToken(apiKey, username):
    hmacString = createHMAC(username, apiKey)
    
    apiKeyByteArr = apiKey.encode("utf-8")
    apiKeyEncodedBase64ByteArr = base64.b64encode(apiKeyByteArr)  
    apiKeyEncodedBase64String = apiKeyEncodedBase64ByteArr.decode()
    
    return apiKeyEncodedBase64String + "." + hmacString
    
def createHMAC(message, secret):                     
    dig = hmac.new(secret.encode("utf-8"), 
               msg=message.encode("utf-8"), 
               digestmod=hashlib.sha256).digest()
    hmacEncodedBase64ByteArr = base64.b64encode(dig) 
    hmacString = hmacEncodedBase64ByteArr.decode()   
    return hmacString

    
username = "<<your_username>>"
apiKey = "<<something like 63239ad-ac82-4122-9872-63009a53b329"

authenticationToken = generateAuthToken(apiKey, username)
```

### Swift iOS 

```Swift
import Foundation

enum HMACAlgorithm {
    case md5, sha1, sha224, sha256, sha384, sha512

    func toCCEnum() -> CCHmacAlgorithm {
        var result: Int = 0
        switch self {
        case .md5:
            result = kCCHmacAlgMD5
        case .sha1:
            result = kCCHmacAlgSHA1
        case .sha224:
            result = kCCHmacAlgSHA224
        case .sha256:
            result = kCCHmacAlgSHA256
        case .sha384:
            result = kCCHmacAlgSHA384
        case .sha512:
            result = kCCHmacAlgSHA512
        }
        return CCHmacAlgorithm(result)
    }
    

    func digestLength() -> Int {
        var result: CInt = 0
        switch self {
        case .md5:
            result = CC_MD5_DIGEST_LENGTH
        case .sha1:
            result = CC_SHA1_DIGEST_LENGTH
        case .sha224:
            result = CC_SHA224_DIGEST_LENGTH
        case .sha256:
            result = CC_SHA256_DIGEST_LENGTH
        case .sha384:
            result = CC_SHA384_DIGEST_LENGTH
        case .sha512:
            result = CC_SHA512_DIGEST_LENGTH
        }
        return Int(result)
    }
}

func stringWithHexString(_ hex: String) -> String
{
    var hex = hex
    var s: String = ""
    while(hex.count > 0) {
        let c: String = hex.substring(to: hex.characters.index(hex.startIndex, offsetBy: 2))
        hex = hex.substring(from: hex.characters.index(hex.startIndex, offsetBy: 2))
        var ch: UInt32 = 0
        Scanner(string: c).scanHexInt32(&ch)
        s = s + String(format: "%c", ch)
    }
    return s
}

extension String {
    
    func digest(_ algorithm: HMACAlgorithm, key: String) -> String {
        let str = self.cString(using: String.Encoding.utf8)
        let strLen = self.lengthOfBytes(using: String.Encoding.utf8)
        let digestLen = algorithm.digestLength()
        let result = UnsafeMutablePointer<CUnsignedChar>.allocate(capacity: digestLen)
        let keyStr = key.cString(using: String.Encoding.utf8)
        let keyLen = key.lengthOfBytes(using: String.Encoding.utf8)
        
        CCHmac(algorithm.toCCEnum(), keyStr!, keyLen, str!, strLen, result)
        let finalResult = Data(bytes: UnsafePointer<UInt8>(result), count: digestLen).base64EncodedString(options: NSData.Base64EncodingOptions())
        result.deinitialize()
        return finalResult
    }
}
```
```Swift
let apiKey = json["payload"]["apiKey"].stringValue
                let username = json["payload"]["username"].stringValue
                let apiKeyBase64 = apiKey.data(using: String.Encoding.utf8)!.base64EncodedString(options: NSData.Base64EncodingOptions())
                let encodedUsernameBase64 = username.digest(HMACAlgorithm.sha256, key: apiKey)
                let authenticationToken = apiKeyBase64+"."+encodedUsernameBase64
```



### Other languages
To see more examples of creating base64 hashes using HMAC SHA256 in different languages see this page https://www.jokecamp.com/blog/examples-of-creating-base64-hashes-using-hmac-sha256-in-different-languages/
