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





<script src="https://gist.github.com/anaselhajjaji/ea6a105a048db3441e7e.js"></script>