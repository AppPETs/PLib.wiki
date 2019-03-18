<div class="header">
<h2 title="Class PLibCrypt" class="title">Class PLibCrypt</h2>
</div>
</ul>
</li>
<pre>public class <span class="typeNameLabel">PLibCrypt</span>
extends java.lang.Object</pre>
<div class="block">Class for encryption and anonymization methods.
 <p>
</li>
</ul>
</div>
<!-- ======== CONSTRUCTOR SUMMARY ======== -->
<h3>Constructor Summary</h3>
<table class="memberSummary" border="0" cellpadding="3" cellspacing="0" summary="Constructor Summary table, listing constructors, and an explanation">
<caption><span class="tabEnd">&nbsp;</span></caption>
<tr>
<th class="colOne" scope="col">Constructor and Description</th>
</tr>
<tr class="altColor">
<td class="colOne"><code><span class="memberNameLink">PLibCrypt</a></span>()</code>&nbsp;</td>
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
<td class="colFirst"><code>static java.lang.String</code></td>
<td class="colLast"><code><span class="memberNameLink">anonymizeObject</a></span>(java.lang.Object&nbsp;source)</code>
<div class="block">Anonymizes a source.</div>
</td>
</tr>
<tr id="i1" class="rowColor">
<td class="colFirst"><code>static java.lang.String</code></td>
<td class="colLast"><code><span class="memberNameLink">byteArrayToHexString</a></span>(byte[]&nbsp;array)</code>&nbsp;</td>
</tr>
<tr id="i2" class="altColor">
<td class="colFirst"><code>static byte[]</code></td>
<td class="colLast"><code><span class="memberNameLink">decrypt</a></span>(android.content.Context&nbsp;context,
       byte[]&nbsp;data)</code>&nbsp;</td>
</tr>
<tr id="i3" class="rowColor">
<td class="colFirst"><code>static AndroidId</a></code></td>
<td class="colLast"><code><span class="memberNameLink">decryptAndroidId</a></span>(android.content.Context&nbsp;context,AndroidId</a>&nbsp;id)</code>&nbsp;</td>
</tr>
<tr id="i4" class="altColor">
<td class="colFirst"><code>static java.math.BigInteger</code></td>
<td class="colLast"><code><span class="memberNameLink">decryptBigInteger</a></span>(android.content.Context&nbsp;context,java.math.BigInteger&nbsp;big)</code>&nbsp;</td>
</tr>
<tr id="i5" class="rowColor">
<td class="colFirst"><code>static IpV4Adr</a></code></td>
<td class="colLast"><code><span class="memberNameLink">decryptIp</a></span>(android.content.Context&nbsp;context,
         IpV4Adr</a>&nbsp;adr)</code>&nbsp;</td>
</tr>
<tr id="i6" class="altColor">
<td class="colFirst"><code>static MacAdr</a></code></td>
<td class="colLast"><code><span class="memberNameLink">decryptMacAdr</a></span>(android.content.Context&nbsp;context,MacAdr</a>&nbsp;mac)</code>&nbsp;</td>
</tr>
<tr id="i7" class="rowColor">
<td class="colFirst"><code>static Numbers</a></code></td>
<td class="colLast"><code><span class="memberNameLink">decryptNumberString</a></span>(android.content.Context&nbsp;context,Numbers</a>&nbsp;numbers)</code>&nbsp;</td>
</tr>
<tr id="i8" class="altColor">
<td class="colFirst"><code>static javax.crypto.CipherOutputStream</code></td>
<td class="colLast"><code><span class="memberNameLink">decryptStream</a></span>(android.content.Context&nbsp;context,
             java.io.FileOutputStream&nbsp;fout)</code>
<div class="block">Adapts a <code>FileOutputStream</code> into a secured <code>CipherOutputStream</code> for
 decryption.</div>
</td>
</tr>
<tr id="i9" class="rowColor">
<td class="colFirst"><code>static java.lang.String</code></td>
<td class="colLast"><code><span class="memberNameLink">decryptString</a></span>(android.content.Context&nbsp;context,
             java.lang.String&nbsp;base64EncodedEncryptedString)</code>&nbsp;</td>
</tr>
<tr id="i10" class="altColor">
<td class="colFirst"><code>static java.lang.String</code></td>
<td class="colLast"><code><span class="memberNameLink">decryptString</a></span>(android.content.Context&nbsp;context,
             java.lang.String&nbsp;input,
             java.lang.String&nbsp;password)</code>&nbsp;</td>
</tr>
<tr id="i11" class="rowColor">
<td class="colFirst"><code>static AndroidId</a></code></td>
<td class="colLast"><code><span class="memberNameLink">encryptAndroidId</a></span>(android.content.Context&nbsp;context,AndroidId</a>&nbsp;id)</code>&nbsp;</td>
</tr>
<tr id="i12" class="altColor">
<td class="colFirst"><code>static java.math.BigInteger</code></td>
<td class="colLast"><code><span class="memberNameLink">encryptBigInteger</a></span>(android.content.Context&nbsp;context,
                 java.math.BigInteger&nbsp;big)</code>&nbsp;</td>
</tr>
<tr id="i13" class="rowColor">
<td class="colFirst"><code>static java.lang.String</code></td>
<td class="colLast"><code><span class="memberNameLink">encryptBytes</a></span>(android.content.Context&nbsp;context,
            byte[]&nbsp;input,
            java.lang.String&nbsp;password)</code>&nbsp;</td>
</tr>
<tr id="i14" class="altColor">
<td class="colFirst"><code>static IpV4Adr</a></code></td>
<td class="colLast"><code><span class="memberNameLink">encryptIp</a></span>(android.content.Context&nbsp;context,
         IpV4Adr</a>&nbsp;adr)</code>&nbsp;</td>
</tr>
<tr id="i15" class="rowColor">
<td class="colFirst"><code>static MacAdr</a></code></td>
<td class="colLast"><code><span class="memberNameLink">encryptMacAdr</a></span>(android.content.Context&nbsp;context,MacAdr</a>&nbsp;mac)</code>&nbsp;</td>
</tr>
<tr id="i16" class="altColor">
<td class="colFirst"><code>static Numbers</a></code></td>
<td class="colLast"><code><span class="memberNameLink">encryptNumberString</a></span>(android.content.Context&nbsp;context,Numbers</a>&nbsp;numbers)</code>&nbsp;</td>
</tr>
<tr id="i17" class="rowColor">
<td class="colFirst"><code>static javax.crypto.CipherInputStream</code></td>
<td class="colLast"><code><span class="memberNameLink">encryptStream</a></span>(android.content.Context&nbsp;context,
java.io.FileInputStream&nbsp;fin)</code>
<div class="block">Adapts a <code>FileInputStream</code> into a secured <code>CipherInputStream</code> for
 encryption.</div>
</td>
</tr>
<tr id="i18" class="altColor">
<td class="colFirst"><code>static java.lang.String</code></td>
<td class="colLast"><code><span class="memberNameLink">encryptString</a></span>(android.content.Context&nbsp;context,
             java.lang.String&nbsp;inputString)</code>&nbsp;</td>
</tr>
<tr id="i19" class="rowColor">
<td class="colFirst"><code>static java.lang.String</code></td>
<td class="colLast"><code><span class="memberNameLink">encryptString</a></span>(android.content.Context&nbsp;context,
             java.lang.String&nbsp;input,
             java.lang.String&nbsp;password)</code>&nbsp;</td>
</tr>
<tr id="i20" class="altColor">
<td class="colFirst"><code>static byte[]</code></td>
<td class="colLast"><code><span class="memberNameLink">hexToBytes</a></span>(java.lang.String&nbsp;str)</code>&nbsp;</td>
</tr>
</table>
<h3>Methods inherited from class&nbsp;java.lang.Object</h3>
<code>equals, getClass, hashCode, notify, notifyAll, toString, wait, wait, wait</code></li>
</ul>
</li>
</ul>
</li>
</ul>
</div>
<!-- ========= CONSTRUCTOR DETAIL ======== -->
</a>
<h3>Constructor Detail</h3>
<a name="PLibCrypt--">
<!--   -->
</a>
<h4>PLibCrypt</h4>
<pre>public&nbsp;PLibCrypt()</pre>
</li>
</ul>
</li>
</ul>
<!-- ============ METHOD DETAIL ========== -->
</a>
<h3>Method Detail</h3>
<a name="encryptStream-android.content.Context-java.io.FileInputStream-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>encryptStream</h4>
<pre>public static&nbsp;javax.crypto.CipherInputStream&nbsp;encryptStream(android.content.Context&nbsp;context,
                                                           java.io.FileInputStream&nbsp;fin)</pre>
<div class="block">Adapts a <code>FileInputStream</code> into a secured <code>CipherInputStream</code> for
 encryption.
 <p>
 THIS METHOD IS REGARDED AS A LEGAL SINK THROUGH THE PLIB!</div>
<dl>
<dt><span class="paramLabel">Parameters:</span></dt>
<dd><code>context</code> - </dd>
<dd><code>fin</code> - the <code>FileInputStream</code></dd>
<dt><span class="returnLabel">Returns:</span></dt>
<dd>a secured <code>CipherInputStream</code> for regarded <Code>FileInputStream</Code>
 for encryption.</dd>
</dl>
</li>
</ul>
<a name="encryptString-android.content.Context-java.lang.String-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>encryptString</h4>
<pre>public static&nbsp;java.lang.String&nbsp;encryptString(android.content.Context&nbsp;context,
                                             java.lang.String&nbsp;inputString)</pre>
</li>
</ul>
<a name="encryptIp-android.content.Context-de.dailab.apppets.plib.stuff.wrapper.IpV4Adr-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>encryptIp</h4>
<pre>public static&nbsp;IpV4Adr</a>&nbsp;encryptIp(android.content.Context&nbsp;context,
                                IpV4Adr</a>&nbsp;adr)</pre>
</li>
</ul>
<a name="encryptMacAdr-android.content.Context-de.dailab.apppets.plib.stuff.wrapper.MacAdr-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>encryptMacAdr</h4>
<pre>public static&nbsp;MacAdr</a>&nbsp;encryptMacAdr(android.content.Context&nbsp;context,MacAdr</a>&nbsp;mac)</pre>
</li>
</ul>
<a name="encryptAndroidId-android.content.Context-de.dailab.apppets.plib.stuff.wrapper.AndroidId-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>encryptAndroidId</h4>
<pre>public static&nbsp;AndroidId</a>&nbsp;encryptAndroidId(android.content.Context&nbsp;context,
AndroidId</a>&nbsp;id)</pre>
</li>
</ul>
<a name="encryptNumberString-android.content.Context-de.dailab.apppets.plib.stuff.wrapper.Numbers-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>encryptNumberString</h4>
<pre>public static&nbsp;Numbers</a>&nbsp;encryptNumberString(android.content.Context&nbsp;context,
Numbers</a>&nbsp;numbers)</pre>
</li>
</ul>
<a name="encryptBigInteger-android.content.Context-java.math.BigInteger-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>encryptBigInteger</h4>
<pre>public static&nbsp;java.math.BigInteger&nbsp;encryptBigInteger(android.content.Context&nbsp;context,
                                                     java.math.BigInteger&nbsp;big)</pre>
</li>
</ul>
<a name="decrypt-android.content.Context-byte:A-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>decrypt</h4>
<pre>public static&nbsp;byte[]&nbsp;decrypt(android.content.Context&nbsp;context,
                             byte[]&nbsp;data)</pre>
</li>
</ul>
<a name="decryptNumberString-android.content.Context-de.dailab.apppets.plib.stuff.wrapper.Numbers-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>decryptNumberString</h4>
<pre>public static&nbsp;Numbers</a>&nbsp;decryptNumberString(android.content.Context&nbsp;context,
Numbers</a>&nbsp;numbers)</pre>
</li>
</ul>
<a name="decryptIp-android.content.Context-de.dailab.apppets.plib.stuff.wrapper.IpV4Adr-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>decryptIp</h4>
<pre>public static&nbsp;IpV4Adr</a>&nbsp;decryptIp(android.content.Context&nbsp;context,
IpV4Adr</a>&nbsp;adr)</pre>
</li>
</ul>
<a name="decryptMacAdr-android.content.Context-de.dailab.apppets.plib.stuff.wrapper.MacAdr-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>decryptMacAdr</h4>
<pre>public static&nbsp;MacAdr</a>&nbsp;decryptMacAdr(android.content.Context&nbsp;context,
MacAdr</a>&nbsp;mac)</pre>
</li>
</ul>
<a name="decryptAndroidId-android.content.Context-de.dailab.apppets.plib.stuff.wrapper.AndroidId-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>decryptAndroidId</h4>
<pre>public static&nbsp;AndroidId</a>&nbsp;decryptAndroidId(android.content.Context&nbsp;context,
AndroidId</a>&nbsp;id)</pre>
</li>
</ul>
<a name="decryptBigInteger-android.content.Context-java.math.BigInteger-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>decryptBigInteger</h4>
<pre>public static&nbsp;java.math.BigInteger&nbsp;decryptBigInteger(android.content.Context&nbsp;context,
                                                     java.math.BigInteger&nbsp;big)</pre>
</li>
</ul>
<a name="decryptString-android.content.Context-java.lang.String-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>decryptString</h4>
<pre>public static&nbsp;java.lang.String&nbsp;decryptString(android.content.Context&nbsp;context,
                                             java.lang.String&nbsp;base64EncodedEncryptedString)</pre>
</li>
</ul>
<a name="decryptStream-android.content.Context-java.io.FileOutputStream-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>decryptStream</h4>
<pre>public static&nbsp;javax.crypto.CipherOutputStream&nbsp;decryptStream(android.content.Context&nbsp;context,
                                                            java.io.FileOutputStream&nbsp;fout)</pre>
<div class="block">Adapts a <code>FileOutputStream</code> into a secured <code>CipherOutputStream</code> for
 decryption.</div>
<dl>
<dt><span class="paramLabel">Parameters:</span></dt>
<dd><code>context</code> - </dd>
<dd><code>fout</code> - the <code>FileOutputStream</code></dd>
<dt><span class="returnLabel">Returns:</span></dt>
<dd>a secured <code>CipherOutputStream</code> for regarded <Code>FileOutputStream</Code>
 for decryption.</dd>
</dl>
</li>
</ul>
<a name="anonymizeObject-java.lang.Object-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>anonymizeObject</h4>
<pre>public static&nbsp;java.lang.String&nbsp;anonymizeObject(java.lang.Object&nbsp;source)</pre>
<div class="block">Anonymizes a source.</div>
<dl>
<dt><span class="paramLabel">Parameters:</span></dt>
<dd><code>source</code> - data to anonymize</dd>
<dt><span class="returnLabel">Returns:</span></dt>
<dd>the anonymized string represantation of a source</dd>
</dl>
</li>
</ul>
<a name="encryptString-android.content.Context-java.lang.String-java.lang.String-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>encryptString</h4>
<pre>public static&nbsp;java.lang.String&nbsp;encryptString(android.content.Context&nbsp;context,
                                             java.lang.String&nbsp;input,
                                             java.lang.String&nbsp;password)</pre>
</li>
</ul>
<a name="encryptBytes-android.content.Context-byte:A-java.lang.String-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>encryptBytes</h4>
<pre>public static&nbsp;java.lang.String&nbsp;encryptBytes(android.content.Context&nbsp;context,
                                            byte[]&nbsp;input,
                                            java.lang.String&nbsp;password)</pre>
</li>
</ul>
<a name="byteArrayToHexString-byte:A-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>byteArrayToHexString</h4>
<pre>public static&nbsp;java.lang.String&nbsp;byteArrayToHexString(byte[]&nbsp;array)</pre>
</li>
</ul>
<a name="decryptString-android.content.Context-java.lang.String-java.lang.String-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>decryptString</h4>
<pre>public static&nbsp;java.lang.String&nbsp;decryptString(android.content.Context&nbsp;context,
                                             java.lang.String&nbsp;input,
                                             java.lang.String&nbsp;password)</pre>
</li>
</ul>
<a name="hexToBytes-java.lang.String-">
<!--   -->
</a>
<ul class="blockListLast">
<li class="blockList">
<h4>hexToBytes</h4>
<pre>public static&nbsp;byte[]&nbsp;hexToBytes(java.lang.String&nbsp;str)</pre>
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
