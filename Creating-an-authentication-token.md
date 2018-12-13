In order to request data from the PegelAlarm servers, you will have to pass your personal authentication token as HTTP-Header named 'X-AUTH-TOKEN'. This page describes how to calculate that authentication token based on your API-key. See our [[Login and apiKey creation]] page to learn how to receive the API-key.

**Attention:** The authentication token is not your apiKey.
 
## HTTP Request (Java)
```Java
...
String authenticationToken = SecurityService.generateAuthToken(apiKey, username); // see class below
request.addHeader("X-AUTH-TOKEN", authenticationToken);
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

    private static final java.lang.String HMAC_ALGO = "HmacSHA256";

    // This is the relevant function:
    public static String generateAuthToken(String apiKey, String username) {
        StringBuilder tokenBuilder = new StringBuilder();
        byte[] hash = createHMAC(username, apiKey);

        String str=Base64.encodeToString(apiKey.getBytes(), Base64.NO_WRAP);
        tokenBuilder.append(str);
        tokenBuilder.append(".");
        tokenBuilder.append(Base64.encodeToString(hash, Base64.NO_WRAP));

        return tokenBuilder.toString();
    }

    private static byte[] createHMAC(String username, String apiKey){
        Mac hmac;
        try {
            hmac = Mac.getInstance(HMAC_ALGO);
            hmac.init(new SecretKeySpec(apiKey.getBytes(), HMAC_ALGO));
            return hmac.doFinal(username.getBytes());
        } catch (NoSuchAlgorithmException | InvalidKeyException e) {
            e.printStackTrace();
        }
        return null;
    }
}
```

### Python



### JavaScript
TBD


