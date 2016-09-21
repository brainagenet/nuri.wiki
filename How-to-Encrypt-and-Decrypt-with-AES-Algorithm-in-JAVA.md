# How to Encrypt and Decrypt with AES Algorithm in JAVA

기본적으로 128-bit(16 bytes) Key는 문제없이 동작하지만 그 이상일 경우, `java.security.InvalidKeyException: Illegal key size` 예외가 발생한다. 그럴 경우 아래의 경로에서 policy file을 다운로드 받아 설치하면 된다.

## Download policy file

  * [for Java 6](http://www.oracle.com/technetwork/java/javase/downloads/jce-6-download-429243.html)
  * [for Java 7](http://www.oracle.com/technetwork/java/javase/downloads/jce-7-download-432124.html)
  * [for Java 8](http://www.oracle.com/technetwork/java/javase/downloads/jce8-download-2133166.html)

## Install policy file

다운로드 받은 policy 압축 파일을 압축을 풀고 `$JAVA_HOME/jre/lib/security`에 파일을 `덮어쓰기`하면 됩니다.

## References

  * [Java JCE(Java Cryptography Extension) AES](http://kwonnam.pe.kr/wiki/java/jce)
  * [How to Encrypt and Decrypt with AES Algorithm in JAVA](http://tech-lead.blogspot.kr/2013/07/how-to-encrypt-and-decrypt-with-aes.html)