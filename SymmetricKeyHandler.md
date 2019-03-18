<!-- ======== START OF CLASS DATA ======== -->
<div class="header">
<h2 title="Class SymmetricKeyHandler" class="title">Class SymmetricKeyHandler</h2>
</div>
<pre>public class <span class="typeNameLabel">SymmetricKeyHandler</span>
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
<td class="colFirst"><code>static int</code></td>
<td class="colLast"><code><span class="memberNameLink">KEY_TYPE_SEED_256_PKI_USAGE</a></span></code>&nbsp;</td>
</tr>
<tr class="rowColor">
<td class="colFirst"><code>static int</code></td>
<td class="colLast"><code><span class="memberNameLink">KEY_TYPE_SYMMETRIC_128_STANDARD</a></span></code>&nbsp;</td>
</tr>
<tr class="altColor">
<td class="colFirst"><code>static int</code></td>
<td class="colLast"><code><span class="memberNameLink">KEY_TYPE_SYMMETRIC_256_STANDARD</a></span></code>&nbsp;</td>
</tr>
<tr class="rowColor">
<td class="colFirst"><code>static int</code></td>
<td class="colLast"><code><span class="memberNameLink">KEY_TYPE_SYMMETRIC_512_STANDARD</a></span></code>&nbsp;</td>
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
<td class="colOne"><code><span class="memberNameLink">SymmetricKeyHandler</a></span>()</code>&nbsp;</td>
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
<td class="colFirst"><code>static byte[]</code></td>
<td class="colLast"><code><span class="memberNameLink">getSalt</a></span>(android.content.Context&nbsp;context,
       int&nbsp;saltSize)</code>
<div class="block">Return a masterkey-dependent salt of desired salt size in bits</div>
</td>
</tr>
<tr id="i1" class="rowColor">
<td class="colFirst"><code>static byte[]</code></td>
<td class="colLast"><code><span class="memberNameLink">getSymmetricKey</a></span>(android.content.Context&nbsp;context,int&nbsp;usageKeyType)</code>
<div class="block">Creates in dependency of the master key a deterministic symmetric key.</div>
</td>
</tr>
<tr id="i2" class="altColor">
<td class="colFirst"><code>static byte[]</code></td>
<td class="colLast"><code><span class="memberNameLink">getSymmetricKey</a></span>(android.content.Context&nbsp;context,java.lang.String&nbsp;usage,int&nbsp;keySize)</code>
<div class="block">Creates in dependency of the master key a deterministic symmetric key.</div>
</td>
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
<div class="details">
<ul class="blockList">
<li class="blockList">

<!-- ========= CONSTRUCTOR DETAIL ======== -->
<h3>Constructor Detail</h3>
<a name="SymmetricKeyHandler--">
<!--   -->
</a>
<h4>SymmetricKeyHandler</h4>
<pre>public&nbsp;SymmetricKeyHandler()</pre>
</li>
</ul>
</li>
</ul>
<!-- ============ METHOD DETAIL ========== -->
<h3>Method Detail</h3>
<a name="getSymmetricKey-android.content.Context-int-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>getSymmetricKey</h4>
<pre>public static&nbsp;byte[]&nbsp;getSymmetricKey(android.content.Context&nbsp;context,
                                     int&nbsp;usageKeyType)</pre>
<div class="block">Creates in dependency of the master key a deterministic symmetric key.</div>
<dl>
<dt><span class="paramLabel">Parameters:</span></dt>
<dd><code>context</code> - the Android app context</dd>
<dd><code>usageKeyType</code> - the usage key type, in dependency of the given type, one unique deterministic key
         will be derived</dd>
<dt><span class="returnLabel">Returns:</span></dt>
<dd><code>byte[]</code> array regarded as a symmetric key</dd>
</dl>
</li>
</ul>
<a name="getSalt-android.content.Context-int-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>getSalt</h4>
<pre>public static&nbsp;byte[]&nbsp;getSalt(android.content.Context&nbsp;context,
                             int&nbsp;saltSize)</pre>
<div class="block">Return a masterkey-dependent salt of desired salt size in bits</div>
<dl>
<dt><span class="paramLabel">Parameters:</span></dt>
<dd><code>context</code> - </dd>
<dd><code>saltSize</code> - either 128, 256 or 512 bits</dd>
<dt><span class="returnLabel">Returns:</span></dt>
</dl>
</li>
</ul>
<a name="getSymmetricKey-android.content.Context-java.lang.String-int-">
<!--   -->
</a>
<ul class="blockListLast">
<li class="blockList">
<h4>getSymmetricKey</h4>
<pre>public static&nbsp;byte[]&nbsp;getSymmetricKey(android.content.Context&nbsp;context,
                                     java.lang.String&nbsp;usage,
                                     int&nbsp;keySize)</pre>
<div class="block">Creates in dependency of the master key a deterministic symmetric key.</div>
<dl>
<dt><span class="paramLabel">Parameters:</span></dt>
<dd><code>context</code> - the Android app context</dd>
<dd><code>usage</code> - the usage, in dependency of the usage description and the desired key size, one
         unique deterministic key will be derived. Make sure to determine the usage by a
         string defined by at most 16 bytes!</dd>
<dd><code>keySize</code> - the desired key size, in dependency of the usage description and the desired key
         size, one unique deterministic key will be derived. Allowed key sizes: 128, 256 or
         512 bit.</dd>
<dt><span class="returnLabel">Returns:</span></dt>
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
