<div class="contentContainer">
<div class="description">
<hr>
<br>
<pre>public class <span class="typeNameLabel">DocumentGenerator</span>
extends java.lang.Object</pre>
<div class="block">Class encapsulating DocX file generation logic</div>
</div>
<div class="summary">
</a>
<h3>Constructor Summary</h3>
<table class="memberSummary" border="0" cellpadding="3" cellspacing="0" summary="Constructor Summary table, listing constructors, and an explanation">
<tbody><tr>
<th class="colOne" scope="col">Constructor and Description</th>
</tr>
<tr class="altColor">
<td class="colOne"><code><span class="memberNameLink"><a href="../csv2docxconverter/DocumentGenerator.html#DocumentGenerator--">DocumentGenerator</a></span>()</code>&nbsp;</td>
</tr>
</tbody></table>

</a>
<h3>Method Summary</h3>
<table class="memberSummary" border="0" cellpadding="3" cellspacing="0" summary="Method Summary table, listing methods, and an explanation">
<th class="colFirst" scope="col">Modifier and Type</th>
<th class="colLast" scope="col">Method and Description</th>
</tr>
<tr id="i0" class="altColor">
<td class="colFirst"><code>XWPFDocument</code></td>
<td class="colLast"><code><span class="memberNameLink"><a href="../csv2docxconverter/DocumentGenerator.html#generateDocx-java.lang.String:A-java.util.List-">generateDocx</a></span>(java.lang.String[]&nbsp;columns,
            java.util.List&nbsp;content)</code>
<div class="block">Generate DocX element from list of the rows containing account information</div>
</td>
</tr>
</tbody></table>
</a>
<h3>Methods inherited from class&nbsp;java.lang.Object</h3>
<code>clone, equals, finalize, getClass, hashCode, notify, notifyAll, toString, wait, wait, wait</code></li>
</div>
<div class="details">
</a>
<h3>Constructor Detail</h3>
<a name="DocumentGenerator--">

</a>
<h4>DocumentGenerator</h4>
<pre>public&nbsp;DocumentGenerator()</pre>
<!--   -->
</a>
<h3>Method Detail</h3>
<a name="generateDocx-java.lang.String:A-java.util.List-">

</a>
<h4>generateDocx</h4>
<pre>public&nbsp;XWPFDocument&nbsp;generateDocx(java.lang.String[]&nbsp;columns,
                                 java.util.List&nbsp;content)</pre>
<div class="block">Generate DocX element from list of the rows containing account information</div>
<dl>
<dt><span class="paramLabel">Parameters:</span></dt>
<dd><code>columns</code> - a list of columns for data parsing</dd>
<dd><code>content</code> - list of data rows for parsing</dd>
<dt><span class="returnLabel">Returns:</span></dt>
<dd>an XWPFDocument representing a DocX file</dd>
</dl>
</div>
</div>