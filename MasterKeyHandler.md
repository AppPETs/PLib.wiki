<!-- ======== START OF CLASS DATA ======== -->
<div class="header">
<h2 title="Class MasterKeyHandler" class="title">Class MasterKeyHandler</h2>
</div>
</ul>
</li>
<pre>public class <span class="typeNameLabel">MasterKeyHandler</span>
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
<td class="colLast"><code><span class="memberNameLink">MASTER_KEY_LEN_BITS_PRE</a></span></code>&nbsp;</td>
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
<td class="colOne"><code><span class="memberNameLink">MasterKeyHandler</a></span>()</code>&nbsp;</td>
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
<td class="colLast"><code><span class="memberNameLink">convertMasterKeyAsString</a></span>(byte[]&nbsp;masterKey)</code>
<div class="block">Converts the byte array master key to a comma-separated string.</div>
</td>
</tr>
<tr id="i1" class="rowColor">
<td class="colFirst"><code>static byte[]</code></td>
<td class="colLast"><code><span class="memberNameLink">convertMasterKeyString</a></span>(java.lang.String&nbsp;sMasterKey)</code>
<div class="block">Converts a prior converted master key as String to a byte array.</div>
</td>
</tr>
<tr id="i2" class="altColor">
<td class="colFirst"><code>static byte[]</code></td>
<td class="colLast"><code><span class="memberNameLink">getMasterKey</a></span>(android.content.Context&nbsp;context)</code>
<div class="block">Returns the plib-depended initially randomly generated master key.</div>
</td>
</tr>
<tr id="i3" class="rowColor">
<td class="colFirst"><code>static byte[]</code></td>
<td class="colLast"><code><span class="memberNameLink">replaceMasterKey</a></span>(android.content.Context&nbsp;context)</code>
<div class="block">Replaces the current master key with a new securly randomly generated one.</div>
</td>
</tr>
<tr id="i4" class="altColor">
<td class="colFirst"><code>static byte[]</code></td>
<td class="colLast"><code><span class="memberNameLink">replaceMasterKey</a></span>(android.content.Context&nbsp;context,
                byte[]&nbsp;newMasterKey)</code>
<div class="block">Replaces the current master key.</div>
</td>
</tr>
</table>

<!--   -->
</a>
<h3>Methods inherited from class&nbsp;java.lang.Object</h3>
<code>equals, getClass, hashCode, notify, notifyAll, toString, wait</code></li>
</ul>
</li>
</ul>
</li>
</ul>
</div>
<!-- ============ FIELD DETAIL =========== -->
<!--   -->
</a>
<h3>Field Detail</h3>
<a name="MASTER_KEY_LEN_BITS_PRE">
<!--   -->
</a>
<ul class="blockListLast">
<li class="blockList">
<h4>MASTER_KEY_LEN_BITS_PRE</h4>
<pre>public static final&nbsp;int MASTER_KEY_LEN_BITS_PRE</pre>
<dl>
<dt><span class="seeLabel">See Also:</span></dt>
<dd>Constant Field Values</a></dd>
</dl>
</li>
</ul>
</li>
</ul>
<!-- ========= CONSTRUCTOR DETAIL ======== -->
<h3>Constructor Detail</h3>
<a name="MasterKeyHandler--">
<!--   -->
</a>
<ul class="blockListLast">
<li class="blockList">
<h4>MasterKeyHandler</h4>
<pre>public&nbsp;MasterKeyHandler()</pre>
</li>
</ul>
</li>
</ul>
<!-- ============ METHOD DETAIL ========== -->
<h3>Method Detail</h3>
<a name="getMasterKey-android.content.Context-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>getMasterKey</h4>
<pre>public static&nbsp;byte[]&nbsp;getMasterKey(android.content.Context&nbsp;context)</pre>
<div class="block">Returns the plib-depended initially randomly generated master key. In dependency of this
 master key, all other keys, seeds, ... have to be generated in a deterministic way.</div>
<dl>
<dt><span class="paramLabel">Parameters:</span></dt>
<dd><code>context</code> - </dd>
<dt><span class="returnLabel">Returns:</span></dt>
<dd>the master key in form of a <code>byte[]</code></dd>
</dl>
</li>
</ul>
<a name="replaceMasterKey-android.content.Context-byte:A-">
<!--   -->
</a>
<h4>replaceMasterKey</h4>
<pre>public static&nbsp;byte[]&nbsp;replaceMasterKey(android.content.Context&nbsp;context,
                                      byte[]&nbsp;newMasterKey)</pre>
<div class="block">Replaces the current master key. This is the only situation, where the old master key is
 accessible for different usages like encryption of old files...</div>
<dl>
<dt><span class="paramLabel">Parameters:</span></dt>
<dd><code>context</code> - </dd>
<dd><code>newMasterKey</code> - the new master key</dd>
<dt><span class="returnLabel">Returns:</span></dt>
<dd>the old master key</dd>
</dl>
</li>
</ul>
<a name="replaceMasterKey-android.content.Context-">
<h4>replaceMasterKey</h4>
<pre>public static&nbsp;byte[]&nbsp;replaceMasterKey(android.content.Context&nbsp;context)</pre>
<div class="block">Replaces the current master key with a new securly randomly generated one. This is the only
 situation, where the old master key is accessible for different usages like encryption of old
 files...</div>
<dl>
<dt><span class="paramLabel">Parameters:</span></dt>
<dd><code>context</code> - </dd>
<dt><span class="returnLabel">Returns:</span></dt>
<dd>the old master key</dd>
</dl>
</li>
</ul>
<a name="convertMasterKeyString-java.lang.String-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>convertMasterKeyString</h4>
<pre>public static&nbsp;byte[]&nbsp;convertMasterKeyString(java.lang.String&nbsp;sMasterKey)</pre>
<div class="block">Converts a prior converted master key as String to a byte array. This operation will fail if
 the last entry of the string code not the current master key version number or if the coded
 size is different to what is expected. In the case of a failed operation, <code>null</code>
 will be returned.</div>
<dl>
<dt><span class="paramLabel">Parameters:</span></dt>
<dd><code>sMasterKey</code> - </dd>
<dt><span class="returnLabel">Returns:</span></dt>
</dl>
</li>
</ul>
<a name="convertMasterKeyAsString-byte:A-">
<!--   -->
</a>
<ul class="blockListLast">
<li class="blockList">
<h4>convertMasterKeyAsString</h4>
<pre>public static&nbsp;java.lang.String&nbsp;convertMasterKeyAsString(byte[]&nbsp;masterKey)</pre>
<div class="block">Converts the byte array master key to a comma-separated string. The last entry is a master
 key version identifier which is not part of the master key itself.</div>
<dl>
<dt><span class="paramLabel">Parameters:</span></dt>
<dd><code>masterKey</code> - the master key</dd>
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
