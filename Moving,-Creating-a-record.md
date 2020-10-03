# Moving, Creating a record
## Each of the methods creates a record if it is new

<dl>
<dt><a href="#makeRoot">record.makeRoot()</a> ⇒ <code>Promise.&lt;Model&gt;</code></dt>
<dd><p>Move the node as root or if the record is new, creates it</p>
</dd>
<dt><a href="#insertBefore">record.insertBefore(node)</a> ⇒ <code>Promise.&lt;Model&gt;</code></dt>
<dd><p>Moves the node as the previous sibling of the target node
if record is new creates it</p>
</dd>
<dt><a href="#insertAfter">record.insertAfter(node)</a> ⇒ <code>Promise.&lt;Model&gt;</code></dt>
<dd><p>Moves the node as the next sibling of the target node
if record is new creates it</p>
</dd>
<dt><a href="#prependTo">record.prependTo(node)</a> ⇒ <code>Promise.&lt;Model&gt;</code></dt>
<dd><p>Moves the node as the first child of the target node
if record is new creates it</p>
</dd>
<dt><a href="#appendTo">record.appendTo(node)</a> ⇒ <code>Promise.&lt;Model&gt;</code></dt>
<dd><p>Moves the node as the last child of the target node
if record is new creates it</p>
</dd>
</dl>

<a name="makeRoot"></a>

## record.makeRoot() ⇒ <code>Promise.&lt;Model&gt;</code>
Move the node as root or if the record is new, creates it

**Throws**:

- Will throw an error if root exists and treeAttribute is false
- Will throw an error if node is the root

<a name="insertBefore"></a>

## record.insertBefore(node) ⇒ <code>Promise.&lt;Model&gt;</code>
Moves the node as the previous sibling of the target node
if record is new creates it

**Throws**:

- Will throw an error if target node is root
- Will throw an error if target node is child
- Will throw an error if target node is same


| Param | Type | Description |
| --- | --- | --- |
| node | <code>Model</code> | Target node |

<a name="insertAfter"></a>

## record.insertAfter(node) ⇒ <code>Promise.&lt;Model&gt;</code>
Moves the node as the next sibling of the target node
if record is new creates it

**Throws**:

- Will throw an error if target node is root
- Will throw an error if target node is child
- Will throw an error if target node is same


| Param | Type | Description |
| --- | --- | --- |
| node | <code>Model</code> | Target node |

<a name="prependTo"></a>

## record.prependTo(node) ⇒ <code>Promise.&lt;Model&gt;</code>
Moves the node as the first child of the target node
if record is new creates it

**Throws**:

- Will throw an error if target node is new record


| Param | Type | Description |
| --- | --- | --- |
| node | <code>Model</code> | Target node |

<a name="appendTo"></a>

## record.appendTo(node) ⇒ <code>Promise.&lt;Model&gt;</code>
Moves the node as the last child of the target node
if record is new creates it

**Throws**:

- Will throw an error if target node is new record


| Param | Type | Description |
| --- | --- | --- |
| node | <code>Model</code> | Target node |
