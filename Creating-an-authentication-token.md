In order to request data from the PegelAlarm servers, you will have to pass your authentication token by adding a HTTP-Header named 'X-AUTH-TOKEN'. **Attention:** The authentication token is not your apiKey. See the following code example(s) on how to calculate your authentication token based on your **username** and **apiKey** (see [[Login and apiKey creation]|Login and apiKey creation]]) using a Base64-HMAC256 algorithm.

## HTTP Request
```Java
...
String authenticationToken = SecurityService.generateAuthToken(apiKey, username);
request.addHeader("X-AUTH-TOKEN", authenticationToken);
...
```

## Calculation of an authentication token

### Java / Android
```Java
package com.yourpackage.name

import android.util.Base64;
import org.androidannotations.annotations.EBean;
import java.security.InvalidKeyException;
import java.security.NoSuchAlgorithmException;
import javax.crypto.Mac;
import javax.crypto.spec.SecretKeySpec;

public class SecurityService {

    private static final java.lang.String HMAC_ALGO = "HmacSHA256";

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

### iOS
TBD

### JavaScript
TBD


