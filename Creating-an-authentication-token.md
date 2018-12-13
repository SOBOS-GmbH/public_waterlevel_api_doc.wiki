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

## Calculation of an authentication token

### Java / Android
```Java
package com.yourpackage.name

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
    apiKeyEncodedBase64ByteArr = base64.b64encode(apiKeyByteArr)        # encode byte array as base64 byte array
    apiKeyEncodedBase64String = apiKeyEncodedBase64ByteArr.decode()
    
    return apiKeyEncodedBase64String + "." + hmacString
    
def createHMAC(message, secret):                     
    dig = hmac.new(secret.encode("utf-8"), 
               msg=message.encode("utf-8"), 
               digestmod=hashlib.sha256).digest()
    hmacEncodedBase64ByteArr = base64.b64encode(dig)        # encode byte array as base64 byte array
    hmacString = hmacEncodedBase64ByteArr.decode()   # convert byte array to string
    return hmacString

    
username = "23degree34w"
apiKey = "470349ad-ae82-4322-9332-66009a53a794"

authenticationToken = generateAuthToken(apiKey, username)
```

To see more examples of creating base64 hashes using HMAC SHA256 in different languages see this page https://www.jokecamp.com/blog/examples-of-creating-base64-hashes-using-hmac-sha256-in-different-languages/
