<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<!-- NewPage -->
<html lang="de">
<head>
<body>
<div class="header">
<h2 title="Class PLibGrantAccess" class="title">Class PLibGrantAccess</h2>
</div>
<pre>public class <span class="typeNameLabel">PLibGrantAccess</span>
extends java.lang.Object</pre>

<!-- ======== CONSTRUCTOR SUMMARY ======== -->

<h3>Constructor Summary</h3>
<table class="memberSummary" border="0" cellpadding="3" cellspacing="0" summary="Constructor Summary table, listing constructors, and an explanation">
<caption><span class="tabEnd">&nbsp;</span></caption>
<tr>
<th class="colOne" scope="col">Constructor and Description</th>
</tr>
<tr class="altColor">
<td class="colOne"><code><span class="memberNameLink">PLibGrantAccess</span>()</code>&nbsp;</td>
</tr>
</table>
</li>
</ul>
<!-- ========== METHOD SUMMARY =========== -->

<h3>Method Summary</h3>
<table class="memberSummary" border="0" cellpadding="3" cellspacing="0" summary="Method Summary table, listing methods, and an explanation">
<caption><span id="t0" class="activeTableTab"></span></span></caption>
<tr>
<th class="colFirst" scope="col">Modifier and Type</th>
<th class="colLast" scope="col">Method and Description</th>
</tr>
<tr id="i0" class="altColor">
<td class="colFirst"><code>static void</code></td>
<td class="colLast"><code><span class="memberNameLink">getAndroidId</span>(android.app.Activity&nbsp;uiActivity,
            java.lang.String&nbsp;reason,
            PLibAccessCallback&lt;java.lang.String&gt;&nbsp;flowAccessCallback,
            boolean&nbsp;achieveDataBeforeDecision)</code>
<div class="block">Requests the android id through the privacy library.</div>
</td>
</tr>
<tr id="i1" class="rowColor">
<td class="colFirst"><code>static void</code></td>
<td class="colLast"><code><span class="memberNameLink">getBluetoothMac</span>(android.app.Activity&nbsp;uiActivity,
               java.lang.String&nbsp;reason,
               PLibAccessCallback</a>&lt;java.lang.String&gt;&nbsp;flowAccessCallback,
               boolean&nbsp;achieveDataBeforeDecision)</code>
<div class="block">Requests the bluetooth mac address through the privacy library.</div>
</td>
</tr>
<tr id="i2" class="altColor">
<td class="colFirst"><code>static void</code></td>
<td class="colLast"><code><span class="memberNameLink">getContacts</a></span>(android.app.Activity&nbsp;uiActivity,
           java.lang.String&nbsp;reason,
           PLibAccessCallback</a>&lt;java.util.List&lt;PlibContact</a>&gt;&gt;&nbsp;flowAccessCallback)</code>
<div class="block">Requests a list of individual selected <code>PlibContacts</code></a> through the privacy library.</div>
</td>
</tr>
<tr id="i3" class="rowColor">
<td class="colFirst"><code>static void</code></td>
<td class="colLast"><code><span class="memberNameLink">getImei</a></span>(android.app.Activity&nbsp;uiActivity,
       java.lang.String&nbsp;reason,
       PLibAccessCallback</a>&lt;java.lang.String&gt;&nbsp;flowAccessCallback,
       boolean&nbsp;achieveDataBeforeDecision)</code>
<div class="block">Requests theIMEI through the privacy library.</div>
</td>
</tr>
<tr id="i4" class="altColor">
<td class="colFirst"><code>static void</code></td>
<td class="colLast"><code><span class="memberNameLink">getLastLocation</a></span>(android.app.Activity&nbsp;uiActivity, java.lang.String&nbsp;reason, PLibAccessCallback</a>&lt;android.location.Location&gt;&nbsp;flowAccessCallback, boolean&nbsp;achieveDataBeforeDecision)</code>
<div class="block">Requests the last known GPS location through the privacy library (if available).</div>
</td>
</tr>
<tr id="i5" class="rowColor">
<td class="colFirst"><code>static void</code></td>
<td class="colLast"><code><span class="memberNameLink">getPhoneNumber</a></span>(android.app.Activity&nbsp;uiActivity,
              java.lang.String&nbsp;reason,
              PLibAccessCallback</a>&lt;java.lang.String&gt;&nbsp;flowAccessCallback,
              boolean&nbsp;achieveDataBeforeDecision)</code>
<div class="block">Requests the phone number through the privacy library.</div>
</td>
</tr>
<tr id="i6" class="altColor">
<td class="colFirst"><code>static void</code></td>
<td class="colLast"><code><span class="memberNameLink">getSimSerialNumber</a></span>(android.app.Activity&nbsp;uiActivity,
                  java.lang.String&nbsp;reason,
                  PLibAccessCallback</a>&lt;java.lang.String&gt;&nbsp;flowAccessCallback,
                  boolean&nbsp;achieveDataBeforeDecision)</code>
<div class="block">Requests the sim serial number through the privacy library.</div>
</td>
</tr>
<tr id="i7" class="rowColor">
<td class="colFirst"><code>static void</code></td>
<td class="colLast"><code><span class="memberNameLink">getSubscriberId</a></span>(android.app.Activity&nbsp;uiActivity,
               java.lang.String&nbsp;reason,
               PLibAccessCallback</a>&lt;java.lang.String&gt;&nbsp;flowAccessCallback,
               boolean&nbsp;achieveDataBeforeDecision)</code>
<div class="block">Requests the subscriber id/imsi through the privacy library.</div>
</td>
</tr>
<tr id="i8" class="altColor">
<td class="colFirst"><code>static void</code></td>
<td class="colLast"><code><span class="memberNameLink">getTestString</a></span>(android.app.Activity&nbsp;uiActivity,
             java.lang.String&nbsp;reason,
             PLibAccessCallback</a>&lt;java.lang.String&gt;&nbsp;flowAccessCallback,
             boolean&nbsp;achieveDataBeforeDecision)</code>&nbsp;</td>
</tr>
<tr id="i9" class="rowColor">
<td class="colFirst"><code>static void</code></td>
<td class="colLast"><code><span class="memberNameLink">getWifiInfo</a></span>(android.app.Activity&nbsp;uiActivity,
           java.lang.String&nbsp;reason,
           PLibAccessCallback</a>&lt;android.net.wifi.WifiInfo&gt;&nbsp;flowAccessCallback,
           boolean&nbsp;achieveDataBeforeDecision)</code>
<div class="block">Requests the wifi info object through the privacy library.</div>
</td>
</tr>
<tr id="i10" class="altColor">
<td class="colFirst"><code>static void</code></td>
<td class="colLast"><code><span class="memberNameLink">getWifiMac</a></span>(android.app.Activity&nbsp;uiActivity,
          java.lang.String&nbsp;reason,
          PLibAccessCallback</a>&lt;java.lang.String&gt;&nbsp;flowAccessCallback,
          boolean&nbsp;achieveDataBeforeDecision)</code>
<div class="block">Requests the wifi mac address through the privacy library.</div>
</td>
</tr>
<tr id="i11" class="rowColor">
<td class="colFirst"><code>static void</code></td>
<td class="colLast"><code><span class="memberNameLink">removeAllAccessDecisions</a></span>(android.content.Context&nbsp;context)</code>
<div class="block">Removes all permanently made access decisions of the privacy library.</div>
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
<a name="PLibGrantAccess--">
<!--   -->
</a>

<h4>PLibGrantAccess</h4>
<pre>public&nbsp;PLibGrantAccess()</pre>
</li>
</ul>
</li>
</ul>
<!-- ============ METHOD DETAIL ========== -->

</a>
<h3>Method Detail</h3>
<a name="getPhoneNumber-android.app.Activity-java.lang.String-de.dailab.apppets.plib.access.helper.PLibAccessCallback-boolean-">
<!--   -->
</a>

<h4>getPhoneNumber</h4>
<pre>public static&nbsp;void&nbsp;getPhoneNumber(android.app.Activity&nbsp;uiActivity,
                                  java.lang.String&nbsp;reason,
                                  PLibAccessCallback</a>&lt;java.lang.String&gt;&nbsp;flowAccessCallback,
                                  boolean&nbsp;achieveDataBeforeDecision)</pre>
<div class="block">Requests the phone number through the privacy library.
 <p>
 The permission to get this data is either defined through previous calls or at runtime by a
 p-lib popup, in which the runtime user is requested to define, whether the data has to be
 granted for request to the caller in its original form or anonymized, if anonymization is
 possible for the given data type. Furthermore, the runtime user can decide to neglect the
 given request. In dependency of the runtime user's decision or, if defined in previous
 sessions, the callback handler will fire up the method <code>grantedData(T
 grantedData)</code> with the original requested data, an anonymized form or a with a
 <code>null</code>-object. Runtime decisions can be made permanently by checking a given
 checkbox within the p-lib popup at runtime. Such permanently decision can be made depend on
 the current position of the stack trace of the caller app or independ of it by checking the
 corresponding checkbox. Permanent decisions can be modified within the p-lib settings.
 <p>
 Permanent decisions will be permanently dependent on the data type which is requested and a
 given description of the method caller, in which the reason why to grant data is shown to the
 runtime user during a popup (and if desired in dependency of the current stack trace).
 <p>
 <b>Please make sure that the caller of this method is in possession of required Android
 Permissions!</b></div>
<dl>
<dt><span class="paramLabel">Parameters:</span></dt>
<dd><code>uiActivity</code> - An <code>Activity</code> UI is required in order to be able to show a popup.</dd>
<dd><code>reason</code> - A string representing a message, in which the runtime caller can get motivated to
         grant access. The string message will be presented to the runtime user during a
         popup.</dd>
<dd><code>flowAccessCallback</code> - A callback, which is fired after user decision (or automatically generated decisions
         due to permanent made decisions)</dd>
<dd><code>achieveDataBeforeDecision</code> - If <code>true</code>, an internal request will be done and shown to the user during
         popup, independent of the user's decision. Note: After an user decision, a second
         call will be done!</dd>
</dl>
</li>
</ul>
<a name="getTestString-android.app.Activity-java.lang.String-de.dailab.apppets.plib.access.helper.PLibAccessCallback-boolean-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>getTestString</h4>
<pre>public static&nbsp;void&nbsp;getTestString(android.app.Activity&nbsp;uiActivity,
                                 java.lang.String&nbsp;reason,
                                 PLibAccessCallback</a>&lt;java.lang.String&gt;&nbsp;flowAccessCallback,
                                 boolean&nbsp;achieveDataBeforeDecision)</pre>
</li>
</ul>
<a name="getAndroidId-android.app.Activity-java.lang.String-de.dailab.apppets.plib.access.helper.PLibAccessCallback-boolean-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>getAndroidId</h4>
<pre>public static&nbsp;void&nbsp;getAndroidId(android.app.Activity&nbsp;uiActivity,
                                java.lang.String&nbsp;reason,
                                PLibAccessCallback</a>&lt;java.lang.String&gt;&nbsp;flowAccessCallback,
                                boolean&nbsp;achieveDataBeforeDecision)</pre>
<div class="block">Requests the android id through the privacy library.
 <p>
 The permission to get this data is either defined through previous calls or at runtime by a
 p-lib popup, in which the runtime user is requested to define, whether the data has to be
 granted for request to the caller in its original form or anonymized, if anonymization is
 possible for the given data type. Furthermore, the runtime user can decide to neglect the
 given request. In dependency of the runtime user's decision or, if defined in previous
 sessions, the callback handler will fire up the method <code>grantedData(T
 grantedData)</code> with the original requested data, an anonymized form or a with a
 <code>null</code>-object. Runtime decisions can be made permanently by checking a given
 checkbox within the p-lib popup at runtime. Such permanently decision can be made depend on
 the current position of the stack trace of the caller app or independ of it by checking the
 corresponding checkbox. Permanent decisions can be modified within the p-lib settings.
 <p>
 Permanent decisions will be permanently dependent on the data type which is requested and a
 given description of the method caller, in which the reason why to grant data is shown to the
 runtime user during a popup (and if desired in dependency of the current stack trace).
 <p>
 <b>Please make sure that the caller of this method is in possession of required Android
 Permissions!</b></div>
<dl>
<dt><span class="paramLabel">Parameters:</span></dt>
<dd><code>uiActivity</code> - An <code>Activity</code> UI is required in order to be able to show a popup.</dd>
<dd><code>reason</code> - A string representing a message, in which the runtime caller can get motivated to
         grant access. The string message will be presented to the runtime user during a
         popup.</dd>
<dd><code>flowAccessCallback</code> - A callback, which is fired after user decision (or automatically generated decisions
         due to permanent made decisions)</dd>
<dd><code>achieveDataBeforeDecision</code> - If <code>true</code>, an internal request will be done and shown to the user during
         popup, independent of the user's decision. Note: After an user decision, a second
         call will be done!</dd>
</dl>
</li>
</ul>
<a name="getImei-android.app.Activity-java.lang.String-de.dailab.apppets.plib.access.helper.PLibAccessCallback-boolean-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>getImei</h4>
<pre>public static&nbsp;void&nbsp;getImei(android.app.Activity&nbsp;uiActivity,
                           java.lang.String&nbsp;reason,
                           PLibAccessCallback</a>&lt;java.lang.String&gt;&nbsp;flowAccessCallback,
                           boolean&nbsp;achieveDataBeforeDecision)</pre>
<div class="block">Requests theIMEI through the privacy library.
 <p>
 The permission to get this data is either defined through previous calls or at runtime by a
 p-lib popup, in which the runtime user is requested to define, whether the data has to be
 granted for request to the caller in its original form or anonymized, if anonymization is
 possible for the given data type. Furthermore, the runtime user can decide to neglect the
 given request. In dependency of the runtime user's decision or, if defined in previous
 sessions, the callback handler will fire up the method <code>grantedData(T
 grantedData)</code> with the original requested data, an anonymized form or a with a
 <code>null</code>-object. Runtime decisions can be made permanently by checking a given
 checkbox within the p-lib popup at runtime. Such permanently decision can be made depend on
 the current position of the stack trace of the caller app or independ of it by checking the
 corresponding checkbox. Permanent decisions can be modified within the p-lib settings.
 <p>
 Permanent decisions will be permanently dependent on the data type which is requested and a
 given description of the method caller, in which the reason why to grant data is shown to the
 runtime user during a popup (and if desired in dependency of the current stack trace).
 <p>
 <b>Please make sure that the caller of this method is in possession of required Android
 Permissions!</b></div>
<dl>
<dt><span class="paramLabel">Parameters:</span></dt>
<dd><code>uiActivity</code> - An <code>Activity</code> UI is required in order to be able to show a popup.</dd>
<dd><code>reason</code> - A string representing a message, in which the runtime caller can get motivated to
         grant access. The string message will be presented to the runtime user during a
         popup.</dd>
<dd><code>flowAccessCallback</code> - A callback, which is fired after user decision (or automatically generated decisions
         due to permanent made decisions)</dd>
<dd><code>achieveDataBeforeDecision</code> - If <code>true</code>, an internal request will be done and shown to the user during
         popup, independent of the user's decision. Note: After an user decision, a second
         call will be done!</dd>
</dl>
</li>
</ul>
<a name="getSimSerialNumber-android.app.Activity-java.lang.String-de.dailab.apppets.plib.access.helper.PLibAccessCallback-boolean-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>getSimSerialNumber</h4>
<pre>public static&nbsp;void&nbsp;getSimSerialNumber(android.app.Activity&nbsp;uiActivity,
                                      java.lang.String&nbsp;reason,
                                      PLibAccessCallback</a>&lt;java.lang.String&gt;&nbsp;flowAccessCallback,
                                      boolean&nbsp;achieveDataBeforeDecision)</pre>
<div class="block">Requests the sim serial number through the privacy library.
 <p>
 The permission to get this data is either defined through previous calls or at runtime by a
 p-lib popup, in which the runtime user is requested to define, whether the data has to be
 granted for request to the caller in its original form or anonymized, if anonymization is
 possible for the given data type. Furthermore, the runtime user can decide to neglect the
 given request. In dependency of the runtime user's decision or, if defined in previous
 sessions, the callback handler will fire up the method <code>grantedData(T
 grantedData)</code> with the original requested data, an anonymized form or a with a
 <code>null</code>-object. Runtime decisions can be made permanently by checking a given
 checkbox within the p-lib popup at runtime. Such permanently decision can be made depend on
 the current position of the stack trace of the caller app or independ of it by checking the
 corresponding checkbox. Permanent decisions can be modified within the p-lib settings.
 <p>
 Permanent decisions will be permanently dependent on the data type which is requested and a
 given description of the method caller, in which the reason why to grant data is shown to the
 runtime user during a popup (and if desired in dependency of the current stack trace).
 <p>
 <b>Please make sure that the caller of this method is in possession of required Android
 Permissions!</b></div>
<dl>
<dt><span class="paramLabel">Parameters:</span></dt>
<dd><code>uiActivity</code> - An <code>Activity</code> UI is required in order to be able to show a popup.</dd>
<dd><code>reason</code> - A string representing a message, in which the runtime caller can get motivated to
         grant access. The string message will be presented to the runtime user during a
         popup.</dd>
<dd><code>flowAccessCallback</code> - A callback, which is fired after user decision (or automatically generated decisions
         due to permanent made decisions)</dd>
<dd><code>achieveDataBeforeDecision</code> - If <code>true</code>, an internal request will be done and shown to the user during
         popup, independent of the user's decision. Note: After an user decision, a second
         call will be done!</dd>
</dl>
</li>
</ul>
<a name="getSubscriberId-android.app.Activity-java.lang.String-de.dailab.apppets.plib.access.helper.PLibAccessCallback-boolean-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>getSubscriberId</h4>
<pre>public static&nbsp;void&nbsp;getSubscriberId(android.app.Activity&nbsp;uiActivity,
                                   java.lang.String&nbsp;reason,
                                   PLibAccessCallback</a>&lt;java.lang.String&gt;&nbsp;flowAccessCallback,
                                   boolean&nbsp;achieveDataBeforeDecision)</pre>
<div class="block">Requests the subscriber id/imsi through the privacy library.
 <p>
 The permission to get this data is either defined through previous calls or at runtime by a
 p-lib popup, in which the runtime user is requested to define, whether the data has to be
 granted for request to the caller in its original form or anonymized, if anonymization is
 possible for the given data type. Furthermore, the runtime user can decide to neglect the
 given request. In dependency of the runtime user's decision or, if defined in previous
 sessions, the callback handler will fire up the method <code>grantedData(T
 grantedData)</code> with the original requested data, an anonymized form or a with a
 <code>null</code>-object. Runtime decisions can be made permanently by checking a given
 checkbox within the p-lib popup at runtime. Such permanently decision can be made depend on
 the current position of the stack trace of the caller app or independ of it by checking the
 corresponding checkbox. Permanent decisions can be modified within the p-lib settings.
 <p>
 Permanent decisions will be permanently dependent on the data type which is requested and a
 given description of the method caller, in which the reason why to grant data is shown to the
 runtime user during a popup (and if desired in dependency of the current stack trace).
 <p>
 <b>Please make sure that the caller of this method is in possession of required Android
 Permissions!</b></div>
<dl>
<dt><span class="paramLabel">Parameters:</span></dt>
<dd><code>uiActivity</code> - An <code>Activity</code> UI is required in order to be able to show a popup.</dd>
<dd><code>reason</code> - A string representing a message, in which the runtime caller can get motivated to
         grant access. The string message will be presented to the runtime user during a
         popup.</dd>
<dd><code>flowAccessCallback</code> - A callback, which is fired after user decision (or automatically generated decisions
         due to permanent made decisions)</dd>
<dd><code>achieveDataBeforeDecision</code> - If <code>true</code>, an internal request will be done and shown to the user during
         popup, independent of the user's decision. Note: After an user decision, a second
         call will be done!</dd>
</dl>
</li>
</ul>
<a name="getLastLocation-android.app.Activity-java.lang.String-de.dailab.apppets.plib.access.helper.PLibAccessCallback-boolean-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>getLastLocation</h4>
<pre>public static&nbsp;void&nbsp;getLastLocation(android.app.Activity&nbsp;uiActivity,
                                   java.lang.String&nbsp;reason,
                                   PLibAccessCallback</a>&lt;android.location.Location&gt;&nbsp;flowAccessCallback,
                                   boolean&nbsp;achieveDataBeforeDecision)</pre>
<div class="block">Requests the last known GPS location through the privacy library (if available). This method
 does not request the device to obtain new locations through the GPS sensor!
 <p>
 The permission to get this data is either defined through previous calls or at runtime by a
 p-lib popup, in which the runtime user is requested to define, whether the data has to be
 granted for request to the caller in its original form or anonymized, if anonymization is
 possible for the given data type. Furthermore, the runtime user can decide to neglect the
 given request. In dependency of the runtime user's decision or, if defined in previous
 sessions, the callback handler will fire up the method <code>grantedData(T
 grantedData)</code> with the original requested data, an anonymized form or a with a
 <code>null</code>-object. Runtime decisions can be made permanently by checking a given
 checkbox within the p-lib popup at runtime. Such permanently decision can be made depend on
 the current position of the stack trace of the caller app or independ of it by checking the
 corresponding checkbox. Permanent decisions can be modified within the p-lib settings.
 <p>
 Permanent decisions will be permanently dependent on the data type which is requested and a
 given description of the method caller, in which the reason why to grant data is shown to the
 runtime user during a popup (and if desired in dependency of the current stack trace).
 <p>
 <b>Please make sure that the caller of this method is in possession of required Android
 Permissions!</b></div>
<dl>
<dt><span class="paramLabel">Parameters:</span></dt>
<dd><code>uiActivity</code> - An <code>Activity</code> UI is required in order to be able to show a popup.</dd>
<dd><code>reason</code> - A string representing a message, in which the runtime caller can get motivated to
         grant access. The string message will be presented to the runtime user during a
         popup.</dd>
<dd><code>flowAccessCallback</code> - A callback, which is fired after user decision (or automatically generated decisions
         due to permanent made decisions)</dd>
<dd><code>achieveDataBeforeDecision</code> - If <code>true</code>, an internal request will be done and shown to the user during
         popup, independent of the user's decision. Note: After an user decision, a second
         call will be done!</dd>
</dl>
</li>
</ul>
<a name="getWifiMac-android.app.Activity-java.lang.String-de.dailab.apppets.plib.access.helper.PLibAccessCallback-boolean-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>getWifiMac</h4>
<pre>public static&nbsp;void&nbsp;getWifiMac(android.app.Activity&nbsp;uiActivity,
                              java.lang.String&nbsp;reason,
                              PLibAccessCallback</a>&lt;java.lang.String&gt;&nbsp;flowAccessCallback,
                              boolean&nbsp;achieveDataBeforeDecision)</pre>
<div class="block">Requests the wifi mac address through the privacy library.
 <p>
 The permission to get this data is either defined through previous calls or at runtime by a
 p-lib popup, in which the runtime user is requested to define, whether the data has to be
 granted for request to the caller in its original form or anonymized, if anonymization is
 possible for the given data type. Furthermore, the runtime user can decide to neglect the
 given request. In dependency of the runtime user's decision or, if defined in previous
 sessions, the callback handler will fire up the method <code>grantedData(T
 grantedData)</code> with the original requested data, an anonymized form or a with a
 <code>null</code>-object. Runtime decisions can be made permanently by checking a given
 checkbox within the p-lib popup at runtime. Such permanently decision can be made depend on
 the current position of the stack trace of the caller app or independ of it by checking the
 corresponding checkbox. Permanent decisions can be modified within the p-lib settings.
 <p>
 Permanent decisions will be permanently dependent on the data type which is requested and a
 given description of the method caller, in which the reason why to grant data is shown to the
 runtime user during a popup (and if desired in dependency of the current stack trace).
 <p>
 <b>Please make sure that the caller of this method is in possession of required Android
 Permissions!</b></div>
<dl>
<dt><span class="paramLabel">Parameters:</span></dt>
<dd><code>uiActivity</code> - An <code>Activity</code> UI is required in order to be able to show a popup.</dd>
<dd><code>reason</code> - A string representing a message, in which the runtime caller can get motivated to
         grant access. The string message will be presented to the runtime user during a
         popup.</dd>
<dd><code>flowAccessCallback</code> - A callback, which is fired after user decision (or automatically generated decisions
         due to permanent made decisions)</dd>
<dd><code>achieveDataBeforeDecision</code> - If <code>true</code>, an internal request will be done and shown to the user during
         popup, independent of the user's decision. Note: After an user decision, a second
         call will be done!</dd>
</dl>
</li>
</ul>
<a name="getBluetoothMac-android.app.Activity-java.lang.String-de.dailab.apppets.plib.access.helper.PLibAccessCallback-boolean-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>getBluetoothMac</h4>
<pre>public static&nbsp;void&nbsp;getBluetoothMac(android.app.Activity&nbsp;uiActivity,
                                   java.lang.String&nbsp;reason,
                                   PLibAccessCallback</a>&lt;java.lang.String&gt;&nbsp;flowAccessCallback,
                                   boolean&nbsp;achieveDataBeforeDecision)</pre>
<div class="block">Requests the bluetooth mac address through the privacy library.
 <p>
 The permission to get this data is either defined through previous calls or at runtime by a
 p-lib popup, in which the runtime user is requested to define, whether the data has to be
 granted for request to the caller in its original form or anonymized, if anonymization is
 possible for the given data type. Furthermore, the runtime user can decide to neglect the
 given request. In dependency of the runtime user's decision or, if defined in previous
 sessions, the callback handler will fire up the method <code>grantedData(T
 grantedData)</code> with the original requested data, an anonymized form or a with a
 <code>null</code>-object. Runtime decisions can be made permanently by checking a given
 checkbox within the p-lib popup at runtime. Such permanently decision can be made depend on
 the current position of the stack trace of the caller app or independ of it by checking the
 corresponding checkbox. Permanent decisions can be modified within the p-lib settings.
 <p>
 Permanent decisions will be permanently dependent on the data type which is requested and a
 given description of the method caller, in which the reason why to grant data is shown to the
 runtime user during a popup (and if desired in dependency of the current stack trace).
 <p>
 <b>Please make sure that the caller of this method is in possession of required Android
 Permissions!</b></div>
<dl>
<dt><span class="paramLabel">Parameters:</span></dt>
<dd><code>uiActivity</code> - An <code>Activity</code> UI is required in order to be able to show a popup.</dd>
<dd><code>reason</code> - A string representing a message, in which the runtime caller can get motivated to
         grant access. The string message will be presented to the runtime user during a
         popup.</dd>
<dd><code>flowAccessCallback</code> - A callback, which is fired after user decision (or automatically generated decisions
         due to permanent made decisions)</dd>
<dd><code>achieveDataBeforeDecision</code> - If <code>true</code>, an internal request will be done and shown to the user during
         popup, independent of the user's decision. Note: After an user decision, a second
         call will be done!</dd>
</dl>
</li>
</ul>
<a name="getWifiInfo-android.app.Activity-java.lang.String-de.dailab.apppets.plib.access.helper.PLibAccessCallback-boolean-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>getWifiInfo</h4>
<pre>public static&nbsp;void&nbsp;getWifiInfo(android.app.Activity&nbsp;uiActivity,
                               java.lang.String&nbsp;reason,
                               PLibAccessCallback</a>&lt;android.net.wifi.WifiInfo&gt;&nbsp;flowAccessCallback,
                               boolean&nbsp;achieveDataBeforeDecision)</pre>
<div class="block">Requests the wifi info object through the privacy library.
 <p>
 The permission to get this data is either defined through previous calls or at runtime by a
 p-lib popup, in which the runtime user is requested to define, whether the data has to be
 granted for request to the caller in its original form or anonymized, if anonymization is
 possible for the given data type. Furthermore, the runtime user can decide to neglect the
 given request. In dependency of the runtime user's decision or, if defined in previous
 sessions, the callback handler will fire up the method <code>grantedData(T
 grantedData)</code> with the original requested data, an anonymized form or a with a
 <code>null</code>-object. Runtime decisions can be made permanently by checking a given
 checkbox within the p-lib popup at runtime. Such permanently decision can be made depend on
 the current position of the stack trace of the caller app or independ of it by checking the
 corresponding checkbox. Permanent decisions can be modified within the p-lib settings.
 <p>
 Permanent decisions will be permanently dependent on the data type which is requested and a
 given description of the method caller, in which the reason why to grant data is shown to the
 runtime user during a popup (and if desired in dependency of the current stack trace).
 <p>
 <b>Please make sure that the caller of this method is in possession of required Android
 Permissions!</b></div>
<dl>
<dt><span class="paramLabel">Parameters:</span></dt>
<dd><code>uiActivity</code> - An <code>Activity</code> UI is required in order to be able to show a popup.</dd>
<dd><code>reason</code> - A string representing a message, in which the runtime caller can get motivated to
         grant access. The string message will be presented to the runtime user during a
         popup.</dd>
<dd><code>flowAccessCallback</code> - A callback, which is fired after user decision (or automatically generated decisions
         due to permanent made decisions)</dd>
<dd><code>achieveDataBeforeDecision</code> - If <code>true</code>, an internal request will be done and shown to the user during
         popup, independent of the user's decision. Note: After an user decision, a second
         call will be done!</dd>
</dl>
</li>
</ul>
<a name="getContacts-android.app.Activity-java.lang.String-de.dailab.apppets.plib.access.helper.PLibAccessCallback-">
<!--   -->
</a>
<ul class="blockList">
<li class="blockList">
<h4>getContacts</h4>
<pre>public static&nbsp;void&nbsp;getContacts(android.app.Activity&nbsp;uiActivity,
                               java.lang.String&nbsp;reason,
PLibAccessCallback</a>&lt;java.util.List&lt;PlibContact</a>&gt;&gt;&nbsp;flowAccessCallback)</pre>
<div class="block">Requests a list of individual selected <code>PlibContacts</code></a> through the privacy library.
 <p>
 The permission to get this data is either defined through previous calls or at runtime by a
 p-lib popup, in which the runtime user is requested to define, whether the data has to be
 granted for request to the caller in its original form or anonymized, if anonymization is
 possible for the given data type. Furthermore, the runtime user can decide to neglect the
 given request. In dependency of the runtime user's decision or, if defined in previous
 sessions, the callback handler will fire up the method <code>grantedData(T
 grantedData)</code> with the original requested data, an anonymized form or a with a
 <code>null</code>-object. Runtime decisions can be made permanently by checking a given
 checkbox within the p-lib popup at runtime. Such permanently decision can be made depend on
 the current position of the stack trace of the caller app or independ of it by checking the
 corresponding checkbox. Permanent decisions can be modified within the p-lib settings.
 <p>
 Permanent decisions will be permanently dependent on the data type which is requested and a
 given description of the method caller, in which the reason why to grant data is shown to the
 runtime user during a popup (and if desired in dependency of the current stack trace).
 <p>
 <b>Please make sure that the caller of this method is in possession of required Android
 Permissions!</b></div>
<dl>
<dt><span class="paramLabel">Parameters:</span></dt>
<dd><code>uiActivity</code> - An <code>Activity</code> UI is required in order to be able to show a popup.</dd>
<dd><code>reason</code> - A string representing a message, in which the runtime caller can get motivated to
         grant access. The string message will be presented to the runtime user during a
         popup.</dd>
<dd><code>flowAccessCallback</code> - A callback, which is fired after user decision (or automatically generated decisions
         due to permanent made decisions)</dd>
</dl>
</li>
</ul>
<a name="removeAllAccessDecisions-android.content.Context-">
<!--   -->
</a>
<ul class="blockListLast">
<li class="blockList">
<h4>removeAllAccessDecisions</h4>
<pre>public static&nbsp;void&nbsp;removeAllAccessDecisions(android.content.Context&nbsp;context)</pre>
<div class="block">Removes all permanently made access decisions of the privacy library.</div>
<dl>
<dt><span class="paramLabel">Parameters:</span></dt>
<dd><code>context</code> - </dd>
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
<!-- ======== END OF BOTTOM NAVBAR ======= -->
</body>
</html>
