# Export the application certificate key hash programmatically
```java
try {
    PackageInfo info = getPackageManager().getPackageInfo(
            getPackageName(),
            PackageManager.GET_SIGNATURES);
    for (Signature signature : info.signatures) {
        MessageDigest md = MessageDigest.getInstance("SHA");
        md.update(signature.toByteArray());
        String keyHash = Base64.encodeToString(md.digest(), Base64.DEFAULT);
        Log.d("KeyHash:", keyHash);
    }
} catch (PackageManager.NameNotFoundException e) {
} catch (NoSuchAlgorithmException e) {
}
```
# Using symmetric keys that are protected by the system keystore (Android M)
Android M introduces a keystore-backed symmetric KeyGenerator, and adds support for the KeyStore.SecretKeyEntry JCA class, which allows storing and retrieving symmetric keys via the standard java.security.KeyStore JCA API. To support this, Android-specific key parameter classes and associated builders have been added to the Android SDK.
Here's how generating and retrieving a 256-bit AES key looks when using the new M APIs:
## Key generation
```java
KeyGenParameterSpec.Builder builder = new KeyGenParameterSpec.Builder("key1",
                    KeyProperties.PURPOSE_ENCRYPT | KeyProperties.PURPOSE_DECRYPT);
KeyGenParameterSpec keySpec = builder
                    .setKeySize(256)
                    .setBlockModes("CBC")
                    .setEncryptionPaddings("PKCS7Padding")
                    .setRandomizedEncryptionRequired(true)
                    .setUserAuthenticationRequired(true)
                    .setUserAuthenticationValidityDurationSeconds(5 * 60)
                    .build();
KeyGenerator kg = KeyGenerator.getInstance("AES", "AndroidKeyStore");
kg.init(keySpec);
SecretKey key = kg.generateKey();

// key retrieval
KeyStore ks = KeyStore.getInstance("AndroidKeyStore");
ks.load(null);

KeyStore.SecretKeyEntry entry = (KeyStore.SecretKeyEntry)ks.getEntry("key1", null);
key = entry.getSecretKey();
```
## Key usage
```java
byte[] secretData = new byte[] { 1, 2, 3, 4, 5, 6 };
KeyStore keyStore = KeyGenerator.getInstance("AndroidKeyStore");
keyStore.Load(null);
SecretKey secretKey = keyStore.getKey("key1", null);
Cipher cipher = Cipher.getInstance("AES/CBC/PKCS7Padding");
cipher.Init(Cipher.ENCRYPT_MODE, secretKey);
//attempt encrypting data
cipher.doFinal(secretData);
// If the user has recently authenticated, you will reach here.