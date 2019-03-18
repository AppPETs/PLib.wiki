<!-- ======== START OF CLASS DATA ======== -->
<div class="header">
<h2 title="Class PLibGrantFlow" class="title">Class PLibGrantFlow</h2>
</div>
<br>
<pre>public class <span class="typeNameLabel">PLibGrantFlow</span>
extends java.lang.Object</pre>
<div class="block">This class represents functionalities with respect to the asyncronous popup approach, in which
 flow decisions can be made by the user at runtime.</div>
</li>
</ul>
</div>
<h3>Constructor Summary</h3>
<table class="memberSummary" border="0" cellpadding="3" cellspacing="0" summary="Constructor Summary table, listing constructors, and an explanation">
<caption><span class="tabEnd">&nbsp;</span></caption>
<tr>
<th class="colOne" scope="col">Constructor and Description</th>
</tr>
<tr class="altColor">
<td class="colOne"><code><span class="memberNameLink">PLibGrantFlow</a></span>()</code>&nbsp;</td>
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
<td class="colFirst"><code>static void</code></td>
<td class="colLast"><code><span class="memberNameLink">removeAllFlowDecisions</a></span>(android.content.Context&nbsp;context)</code>
<div class="block">Removes all made persistent decisions from the plib.</div>
</td>
</tr>
<tr id="i1" class="rowColor">
<td class="colFirst"><code>static void</code></td>
<td class="colLast"><code><span class="memberNameLink">requestDataFlow</a></span>(android.app.Activity&nbsp;uiActivity,
               PLibDataSource</a>&nbsp;dataSource,
               PLibFlowCallback</a>&nbsp;flowCallback)</code>
<div class="block">Requests permission for data flow by the user at runtime.</div>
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
<!-- ========= CONSTRUCTOR DETAIL ======== -->
<h3>Constructor Detail</h3>
<a name="PLibGrantFlow--">
<!--   -->
</a>
<ul class="blockListLast">
<li class="blockList">
<h4>PLibGrantFlow</h4>
<pre>public&nbsp;PLibGrantFlow()</pre>
</li>
</ul>
</li>
</ul>
<!-- ============ METHOD DETAIL ========== -->

<h3>Method Detail</h3>
<a name="removeAllFlowDecisions-android.content.Context-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>removeAllFlowDecisions</h4>
<pre>public static&nbsp;void&nbsp;removeAllFlowDecisions(android.content.Context&nbsp;context)</pre>
<div class="block">Removes all made persistent decisions from the plib.</div>
<dl>
<dt><span class="paramLabel">Parameters:</span></dt>
<dd><code>context</code> - the context</dd>
</dl>
</li>
</ul>
<a name="requestDataFlow-android.app.Activity-de.dailab.apppets.plib.async.helper.PLibDataSource-de.dailab.apppets.plib.async.helper.PLibFlowCallback-">
<!--   -->
</a>
<ul class="blockListLast">
<li class="blockList">
<h4>requestDataFlow</h4>
<pre>public static&nbsp;void&nbsp;requestDataFlow(android.app.Activity&nbsp;uiActivity,
                                   PLibDataSource</a>&nbsp;dataSource,
                                   PLibFlowCallback</a>&nbsp;flowCallback)</pre>
<div class="block">Requests permission for data flow by the user at runtime. This is done by a trusted plib
 popup, where dhe data flow is visualized and some information is shown to the user. The user
 can either agree on the data flow or denies it. In case where the object as the data to send
 somewhere is a string, the user can also select anonymize. Once the user grants data flow,
 regarded data is marked to be allowed to leave the app or device. In form of a visible
 checkbox, the user can let the plib persist given decisions for future requests. Such
 persistent decisions are regarded as unique in dependency of following attributes: the data
 type (class name), the decription about the flow (defined by the caller of this method within
 the data source wrapper), and the current stack trace of called method.
 <p>
 THIS METHOD IS REGARDED AS A LEGAL SINK THROUGH THE PLIB!</div>
<dl>
<dt><span class="paramLabel">Parameters:</span></dt>
<dd><code>uiActivity</code> - Since a popup is shown to the user, an ui in form of an activity is required.</dd>
<dd><code>dataSource</code> - A generous wrapper for the data, for which a flow is requested. See
         <code>PLibDataSource</code>.</dd>
<dd><code>flowCallback</code> - A <code>PLibFlowCallback</code> callback, in which in dependeny of the user
         selection, represented data will be available: <code>null</code> when flow is not
         permited, the original content if it is permited or an anomyzed representation, if
         the user selected grant.</dd>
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
