<div class="header">
<h2 title="Class KeyStoreHandler" class="title">Class KeyStoreHandler</h2>
</div>
<pre>public class <span class="typeNameLabel">KeyStoreHandler</span>
extends java.lang.Object</pre>
</li>
</ul>
</div>

<!-- =========== FIELD SUMMARY =========== -->
<h3>Field Summary</h3>
<table class="memberSummary" border="0" cellpadding="3" cellspacing="0" summary="Field Summary table, listing fields, and an explanation">
<caption><span class="tabEnd">&nbsp;</span></caption>
<tr>
<th class="colFirst" scope="col">Modifier and Type</th>
<th class="colLast" scope="col">Field and Description</th>
</tr>
<tr class="altColor">
<td class="colFirst"><code>static java.lang.String</code></td>
<td class="colLast"><code><span class="memberNameLink">KEYSTORE_PLIB_ALIAS</a></span></code>&nbsp;</td>
</tr>
<tr class="rowColor">
<td class="colFirst"><code>static java.lang.String</code></td>
<td class="colLast"><code><span class="memberNameLink">KEYSTORE_PLIB_KEY_PWD</a></span></code>&nbsp;</td>
</tr>
<tr class="altColor">
<td class="colFirst"><code>static java.lang.String</code></td>
<td class="colLast"><code><span class="memberNameLink">KEYSTORE_PWD</a></span></code>&nbsp;</td>
</tr>
<tr class="rowColor">
<td class="colFirst"><code>static java.lang.String</code></td>
<td class="colLast"><code><span class="memberNameLink">KEYSTORE_SUB_PATH</a></span></code>&nbsp;</td>
</tr>
</table>
</li>
</ul>
<!-- ======== CONSTRUCTOR SUMMARY ======== -->
<h3>Constructor Summary</h3>
<table class="memberSummary" border="0" cellpadding="3" cellspacing="0" summary="Constructor Summary table, listing constructors, and an explanation">
<caption><span class="tabEnd">&nbsp;</span></caption>
<tr>
<th class="colOne" scope="col">Constructor and Description</th>
</tr>
<tr class="altColor">
<td class="colOne"><code><span class="memberNameLink">KeyStoreHandler</a></span>()</code>&nbsp;</td>
</tr>
</table>
</li>
</ul>
<!-- ========== METHOD SUMMARY =========== -->
<h3>Method Summary</h3>
<table class="memberSummary" border="0" cellpadding="3" cellspacing="0" summary="Method Summary table, listing methods, and an explanation">
<caption><span id="t0" class="activeTableTab"><span class="tabEnd">&nbsp;</span></span><span id="t1" class="tableTab"><span class="tabEnd">&nbsp;</span></span><span id="t4" class="tableTab"><span class="tabEnd">&nbsp;</span></span></caption>
<tr>
<th class="colFirst" scope="col">Modifier and Type</th>
<th class="colLast" scope="col">Method and Description</th>
</tr>
<tr id="i0" class="altColor">
<td class="colFirst"><code>static java.security.cert.Certificate</code></td>
<td class="colLast"><code><span class="memberNameLink">getPlibCertificate</a></span>(android.content.Context&nbsp;context)</code>
<div class="block">Returns the self-signed plib certificate containing the rsa public key</div>
</td>
</tr>
<tr id="i1" class="rowColor">
<td class="colFirst"><code>static java.security.KeyStore</code></td>
<td class="colLast"><code><span class="memberNameLink">getPlibKeyStore</a></span>(android.content.Context&nbsp;context)</code>
<div class="block">Requests the plib keystore</div>
</td>
</tr>
<tr id="i2" class="altColor">
<td class="colFirst"><code>static java.security.PrivateKey</code></td>
<td class="colLast"><code><span class="memberNameLink">getPlibPrivateKey</a></span>(android.content.Context&nbsp;context)</code>&nbsp;</td>
</tr>
<tr id="i3" class="rowColor">
<td class="colFirst"><code>static java.security.PublicKey</code></td>
<td class="colLast"><code><span class="memberNameLink">getPlibPublicKey</a></span>(android.content.Context&nbsp;context)</code>
<div class="block">Returns the plib public key</div>
</td>
</tr>
<tr id="i4" class="altColor">
<td class="colFirst"><code>static javax.net.ssl.SSLSocket</code></td>
<td class="colLast"><code><span class="memberNameLink">getSecureSocket</a></span>(android.content.Context&nbsp;context,boolean&nbsp;withOsTrustedCertificates)</code>
<div class="block">Creates a secure tls socket in consideration of p-lib own certificate and trusted
 certificates</div>
</td>
</tr>
<tr id="i5" class="rowColor">
<td class="colFirst"><code>static javax.net.ssl.SSLSocket</code></td>
<td class="colLast"><code><span class="memberNameLink">getSecureSocket</a></span>(android.content.Context&nbsp;context,java.lang.String&nbsp;adr,int&nbsp;port,boolean&nbsp;withOsTrustedCertificates)</code>
<div class="block">Creates a secure tls socket and connects to a given adress and port in consideration of p-lib
 own certificate and trusted certificates</div>
</td>
</tr>
<tr id="i6" class="altColor">
<td class="colFirst"><code>static javax.net.ssl.SSLServerSocket</code></td>
<td class="colLast"><code><span class="memberNameLink">getSecureSocketServer</a></span>(android.content.Context&nbsp;context,int&nbsp;port,boolean&nbsp;withClientAuthentication,boolean&nbsp;withOsTrustedCertificates)</code>
<div class="block">Creates a secure TLS socket binded to given port in consideration of p-lib own certificate
 and trusted certificates</div>
</td>
</tr>
<tr id="i7" class="rowColor">
<td class="colFirst"><code>static boolean</code></td>
<td class="colLast"><code><span class="memberNameLink">renewPlibCertificate</a></span>(android.content.Context&nbsp;context)</code>
<div class="block">Let create a new Plib certificate and a corresponding private key.</div>
</td>
</tr>
<tr id="i8" class="altColor">
<td class="colFirst"><code>static boolean</code></td>
<td class="colLast"><code><span class="memberNameLink">setCertificateEntry</a></span>(android.content.Context&nbsp;context,java.lang.String&nbsp;alias,java.security.cert.Certificate&nbsp;certificate)</code>
<div class="block">REST</div>
</td>
</tr>
</table>
<h3>Methods inherited from class&nbsp;java.lang.Object</h3>
<code>equals, getClass, hashCode, notify, notifyAll, toString, wait</code></li>
</ul>
</li>
</ul>
</li>
</ul>
</div>
<!-- ========= CONSTRUCTOR DETAIL ======== -->
<h3>Constructor Detail</h3>
<a name="KeyStoreHandler--">
<!--   -->
</a>

<h4>KeyStoreHandler</h4>
<pre>public&nbsp;KeyStoreHandler()</pre>
</li>
</ul>
</li>
</ul>
<!-- ============ METHOD DETAIL ========== -->

<h3>Method Detail</h3>
<a name="getPlibPrivateKey-android.content.Context-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>getPlibPrivateKey</h4>
<pre>public static&nbsp;java.security.PrivateKey&nbsp;getPlibPrivateKey(android.content.Context&nbsp;context)</pre>
</li>
</ul>
<a name="getPlibPublicKey-android.content.Context-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>getPlibPublicKey</h4>
<pre>public static&nbsp;java.security.PublicKey&nbsp;getPlibPublicKey(android.content.Context&nbsp;context)</pre>
<div class="block">Returns the plib public key</div>
<dl>
<dt><span class="paramLabel">Parameters:</span></dt>
<dd><code>context</code> - </dd>
<dt><span class="returnLabel">Returns:</span></dt>
</dl>
</li>
</ul>
<a name="getPlibCertificate-android.content.Context-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>getPlibCertificate</h4>
<pre>public static&nbsp;java.security.cert.Certificate&nbsp;getPlibCertificate(android.content.Context&nbsp;context)</pre>
<div class="block">Returns the self-signed plib certificate containing the rsa public key</div>
<dl>
<dt><span class="paramLabel">Parameters:</span></dt>
<dd><code>context</code> - </dd>
<dt><span class="returnLabel">Returns:</span></dt>
</dl>
</li>
</ul>
<a name="getPlibKeyStore-android.content.Context-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>getPlibKeyStore</h4>
<pre>public static&nbsp;java.security.KeyStore&nbsp;getPlibKeyStore(android.content.Context&nbsp;context)</pre>
<div class="block">Requests the plib keystore</div>
<dl>
<dt><span class="paramLabel">Parameters:</span></dt>
<dd><code>context</code> - </dd>
<dt><span class="returnLabel">Returns:</span></dt>
</dl>
</li>
</ul>
<a name="renewPlibCertificate-android.content.Context-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>renewPlibCertificate</h4>
<pre>public static&nbsp;boolean&nbsp;renewPlibCertificate(android.content.Context&nbsp;context)</pre>
<div class="block">Let create a new Plib certificate and a corresponding private key.</div>
<dl>
<dt><span class="paramLabel">Parameters:</span></dt>
<dd><code>context</code> - </dd>
</dl>
</li>
</ul>
<a name="setCertificateEntry-android.content.Context-java.lang.String-java.security.cert.Certificate-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>setCertificateEntry</h4>
<pre>public static&nbsp;boolean&nbsp;setCertificateEntry(android.content.Context&nbsp;context,
                                          java.lang.String&nbsp;alias,
                                          java.security.cert.Certificate&nbsp;certificate)</pre>
<div class="block">REST</div>
</li>
</ul>
<a name="test-android.content.Context-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>test</h4>
<pre>public static&nbsp;void&nbsp;test(android.content.Context&nbsp;context)
                 throws java.lang.Exception</pre>
<dl>
<dt><span class="throwsLabel">Throws:</span></dt>
<dd><code>java.lang.Exception</code></dd>
</dl>
</li>
</ul>
<a name="getSecureSocket-android.content.Context-java.lang.String-int-boolean-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>getSecureSocket</h4>
<pre>public static&nbsp;javax.net.ssl.SSLSocket&nbsp;getSecureSocket(android.content.Context&nbsp;context,
                                                      java.lang.String&nbsp;adr,
                                                      int&nbsp;port,
                                                      boolean&nbsp;withOsTrustedCertificates)
                                               throws java.security.UnrecoverableKeyException,
                                                      java.security.NoSuchAlgorithmException,
                                                      java.security.KeyStoreException,
                                                      java.security.KeyManagementException,
                                                      java.io.IOException</pre>
<div class="block">Creates a secure tls socket and connects to a given adress and port in consideration of p-lib
 own certificate and trusted certificates</div>
<dl>
<dt><span class="paramLabel">Parameters:</span></dt>
<dd><code>context</code> - </dd>
<dd><code>adr</code> - </dd>
<dd><code>port</code> - </dd>
<dd><code>withOsTrustedCertificates</code> - regard os based regarded trusted certificates also as trusted</dd>
<dt><span class="returnLabel">Returns:</span></dt>
<dt><span class="throwsLabel">Throws:</span></dt>
<dd><code>java.security.UnrecoverableKeyException</code></dd>
<dd><code>java.security.NoSuchAlgorithmException</code></dd>
<dd><code>java.security.KeyStoreException</code></dd>
<dd><code>java.security.KeyManagementException</code></dd>
<dd><code>java.io.IOException</code></dd>
</dl>
</li>
</ul>
<a name="getSecureSocket-android.content.Context-boolean-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>getSecureSocket</h4>
<pre>public static&nbsp;javax.net.ssl.SSLSocket&nbsp;getSecureSocket(android.content.Context&nbsp;context,
                                                      boolean&nbsp;withOsTrustedCertificates)
                                               throws java.security.UnrecoverableKeyException,
                                                      java.security.NoSuchAlgorithmException,
                                                      java.security.KeyStoreException,
                                                      java.security.KeyManagementException,
                                                      java.io.IOException</pre>
<div class="block">Creates a secure tls socket in consideration of p-lib own certificate and trusted
 certificates</div>
<dl>
<dt><span class="paramLabel">Parameters:</span></dt>
<dd><code>context</code> - </dd>
<dd><code>withOsTrustedCertificates</code> - regard os based regarded trusted certificates also as trusted</dd>
<dt><span class="returnLabel">Returns:</span></dt>
<dt><span class="throwsLabel">Throws:</span></dt>
<dd><code>java.security.UnrecoverableKeyException</code></dd>
<dd><code>java.security.NoSuchAlgorithmException</code></dd>
<dd><code>java.security.KeyStoreException</code></dd>
<dd><code>java.security.KeyManagementException</code></dd>
<dd><code>java.io.IOException</code></dd>
</dl>
</li>
</ul>
<a name="getSecureSocketServer-android.content.Context-int-boolean-boolean-">
<!--   -->
</a>
<ul class="blockListLast">
<li class="blockList">
<h4>getSecureSocketServer</h4>
<pre>public static&nbsp;javax.net.ssl.SSLServerSocket&nbsp;getSecureSocketServer(android.content.Context&nbsp;context,
                                                                  int&nbsp;port,
                                                                  boolean&nbsp;withClientAuthentication,
                                                                  boolean&nbsp;withOsTrustedCertificates)
                                                           throws java.security.UnrecoverableKeyException,
                                                                  java.security.NoSuchAlgorithmException,
                                                                  java.security.KeyStoreException,
                                                                  java.security.KeyManagementException,
                                                                  java.io.IOException</pre>
<div class="block">Creates a secure TLS socket binded to given port in consideration of p-lib own certificate
 and trusted certificates</div>
<dl>
<dt><span class="paramLabel">Parameters:</span></dt>
<dd><code>context</code> - </dd>
<dd><code>port</code> - </dd>
<dd><code>withClientAuthentication</code> - if true, connected clients should also be authentcated with existing certificates.</dd>
<dd><code>withOsTrustedCertificates</code> - regard os based regarded trusted certificates also as trusted</dd>
<dt><span class="returnLabel">Returns:</span></dt>
<dt><span class="throwsLabel">Throws:</span></dt>
<dd><code>java.security.UnrecoverableKeyException</code></dd>
<dd><code>java.security.NoSuchAlgorithmException</code></dd>
<dd><code>java.security.KeyStoreException</code></dd>
<dd><code>java.security.KeyManagementException</code></dd>
<dd><code>java.io.IOException</code></dd>
</dl>
</li>
</ul>
</li>
</ul>
</li>
</ul>
</div>
</div>
<!-- ========= END OF CLASS DATA ========= -->
</body>
</html>
