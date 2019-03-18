<!-- ======== START OF CLASS DATA ======== -->
<div class="header">
<h2 title="Class PLibSettingsActivity" class="title">Class PLibSettingsActivity</h2>
</div>
<pre>public final class <span class="typeNameLabel">PLibSettingsActivity</span>
extends android.support.v7.app.AppCompatActivity</pre>
<div class="block">This class represents the plib user interface. This class is a classical
 Android-<code>Activity</code>-class. In order to connect the plib ui into an app, the following
 call has to be done (e.g., from the app's settings, <code>this</code> represents the class of the
 app ui, typically an <code>Activity</code>):
 <p>
 <code>startActivity(new Intent(this, PLibSettingsActivity.class));</code>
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
<td class="colOne"><code><span class="memberNameLink">PLibSettingsActivity</a></span>()</code>&nbsp;</td>
</tr>
</table>
</li>
</ul>
<!-- ========== METHOD SUMMARY =========== -->

<h3>Method Summary</h3>
<table class="memberSummary" border="0" cellpadding="3" cellspacing="0" summary="Method Summary table, listing methods, and an explanation">
<caption><span id="t0" class="activeTableTab"><span class="tabEnd">&nbsp;</span></span><span id="t1" class="tableTab"><span class="tabEnd">&nbsp;</span></span><span id="t2" class="tableTab"><span class="tabEnd">&nbsp;</span></span><span id="t4" class="tableTab"><span class="tabEnd">&nbsp;</span></span></caption>
<tr>
<th class="colFirst" scope="col">Modifier and Type</th>
<th class="colLast" scope="col">Method and Description</th>
</tr>
<tr id="i0" class="altColor">
<td class="colFirst"><code>boolean</code></td>
<td class="colLast"><code><span class="memberNameLink">onCreateOptionsMenu</a></span>(android.view.Menu&nbsp;menu)</code>&nbsp;</td>
</tr>
<tr id="i1" class="rowColor">
<td class="colFirst"><code>boolean</code></td>
<td class="colLast"><code><span class="memberNameLink">onOptionsItemSelected</a></span>(android.view.MenuItem&nbsp;item)</code>&nbsp;</td>
</tr>
<tr id="i2" class="altColor">
<td class="colFirst"><code>static void</code></td>
<td class="colLast"><code><span class="memberNameLink">showPlibUi</a></span>(android.app.Activity&nbsp;activity)</code>
<div class="block">Opens the plib ui.</div>
</td>
</tr>
</table>

</a>
<h3>Methods inherited from class&nbsp;java.lang.Object</h3>
<code>equals, getClass, hashCode, notify, notifyAll, toString, wait</code></li>
</ul>
</li>
</ul>
</li>
</ul>
</div>
<div class="details">
<!-- ========= CONSTRUCTOR DETAIL ======== -->
<!--   -->
</a>
<h3>Constructor Detail</h3>
<a name="PLibSettingsActivity--">
<!--   -->
</a>
<h4>PLibSettingsActivity</h4>
<pre>public&nbsp;PLibSettingsActivity()</pre>
</li>
</ul>
</li>
</ul>
<!-- ============ METHOD DETAIL ========== -->
<h3>Method Detail</h3>
<a name="showPlibUi-android.app.Activity-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>showPlibUi</h4>
<pre>public static&nbsp;void&nbsp;showPlibUi(android.app.Activity&nbsp;activity)</pre>
<div class="block">Opens the plib ui.</div>
<dl>
<dt><span class="paramLabel">Parameters:</span></dt>
<dd><code>activity</code> - an UI in form of a source <code>Activity</code>.</dd>
</dl>
</li>
</ul>
<a name="onCreateOptionsMenu-android.view.Menu-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>onCreateOptionsMenu</h4>
<pre>public&nbsp;boolean&nbsp;onCreateOptionsMenu(android.view.Menu&nbsp;menu)</pre>
<dl>
<dt><span class="overrideSpecifyLabel">Overrides:</span></dt>
<dd><code>onCreateOptionsMenu</code>&nbsp;in class&nbsp;<code>android.app.Activity</code></dd>
</dl>
</li>
</ul>
<a name="onOptionsItemSelected-android.view.MenuItem-">
<!--   -->
</a>
<ul class="blockListLast">
<li class="blockList">
<h4>onOptionsItemSelected</h4>
<pre>public&nbsp;boolean&nbsp;onOptionsItemSelected(android.view.MenuItem&nbsp;item)</pre>
<dl>
<dt><span class="overrideSpecifyLabel">Overrides:</span></dt>
<dd><code>onOptionsItemSelected</code>&nbsp;in class&nbsp;<code>android.app.Activity</code></dd>
</dl>
</li>
</ul>
</li>
</ul>
</li>
</ul>
</div>
</div>
</body>
</html>