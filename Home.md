## Functions

<dl>
<dt><a href="#roots">Model.roots([options])</a> ⇒ <code>Promise.&lt;Array.&lt;Model&gt;&gt;</code></dt>
<dd><p>Get the root nodes</p>
</dd>
<dt><a href="#allLeaves">Model.leaves([options])</a> ⇒ <code>Promise.&lt;Array.&lt;Model&gt;&gt;</code></dt>
<dd><p>Get the leaf nodes</p>
</dd>
<dt><a href="#getTree">Model.getTree([depth], [tree], [options])</a> ⇒ <code>Promise.&lt;Array.&lt;Model&gt;&gt;</code></dt>
<dd><p>Get tree nodes</p>
</dd>
<dt><a href="#isRoot">record.isRoot()</a> ⇒ <code>boolean</code></dt>
<dd><p>Test if node is root</p>
</dd>
<dt><a href="#isLeaf">record.isLeaf()</a> ⇒ <code>boolean</code></dt>
<dd><p>Test if node is leaf</p>
</dd>
<dt><a href="#hasChild">record.hasChild()</a> ⇒ <code>boolean</code></dt>
<dd><p>Test if node has child</p>
</dd>
<dt><a href="#isChildOf">record.isChildOf(node)</a> ⇒ <code>boolean</code></dt>
<dd><p>Test if node is child of target node</p>
</dd>
<dt><a href="#isParentOf">record.isParentOf(node)</a> ⇒ <code>boolean</code></dt>
<dd><p>Test if node is parent of target node</p>
</dd>
<dt><a href="#leaves">record.leaves()</a> ⇒ <code>Promise.&lt;Array.&lt;Model&gt;&gt;</code></dt>
<dd><p>Get child leaf nodes</p>
</dd>
<dt><a href="#children">record.children([depth], [options])</a> ⇒ <code>Promise.&lt;Array.&lt;Model&gt;&gt;</code></dt>
<dd><p>Get children nodes</p>
</dd>
<dt><a href="#parents">record.parents([depth], [options])</a> ⇒ <code>Promise.&lt;Array.&lt;Model&gt;&gt;</code></dt>
<dd><p>Get parent nodes</p>
</dd>
<dt><a href="#prev">record.prev()</a> ⇒ <code>Promise.&lt;Model&gt;</code></dt>
<dd><p>Get next sibling node</p>
</dd>
<dt><a href="#next">record.next()</a> ⇒ <code>Promise.&lt;Model&gt;</code></dt>
<dd><p>Get previous sibling node</p>
</dd>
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
<dt><a href="#isEqual">record.isEqual(node)</a> ⇒ <code>boolean</code></dt>
<dd><p>Test if node is equal target node</p>
</dd>
</dl>

<a name="roots"></a>

## static Model.roots([options]) ⇒ <code>Promise.&lt;Array.&lt;Model&gt;&gt;</code>
Get the root nodes

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [options] | <code>object</code> | <code>{}</code> | Sequelize query options |

<a name="allLeaves"></a>

## static Model.leaves([options]) ⇒ <code>Promise.&lt;Array.&lt;Model&gt;&gt;</code>
Get the leaf nodes

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [options] | <code>object</code> | <code>{}</code> | Sequelize query options |
 
<a name="getTree"></a>

## static Model.getTree([depth], [tree], [options]) ⇒ <code>Promise.&lt;Array.&lt;Model&gt;&gt;</code>
Get tree nodes

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [depth] | <code>int</code> | <code>null</code> | Depth leave blank to get the whole tree |
| [tree] | <code>int</code> | <code>null</code> | Tree id |
| [options] | <code>object</code> | <code>{}</code> | Sequelize query options |

<a name="isRoot"></a>

## record.isRoot() ⇒ <code>boolean</code>
Test if node is root

<a name="isLeaf"></a>

## record.isLeaf() ⇒ <code>boolean</code>
Test if node is leaf

<a name="hasChild"></a>

## record.hasChild() ⇒ <code>boolean</code>
Test if node has child

<a name="isChildOf"></a>

## record.isChildOf(node) ⇒ <code>boolean</code>
Test if node is child of target node
 

| Param | Type | Description |
| --- | --- | --- |
| node | <code>Model</code> | Target node |

<a name="isParentOf"></a>

## record.isParentOf(node) ⇒ <code>boolean</code>
Test if node is parent of target node


| Param | Type | Description |
| --- | --- | --- |
| node | <code>Model</code> | Target node |

<a name="leaves"></a>

## record.leaves([options]) ⇒ <code>Promise.&lt;Array.&lt;Model&gt;&gt;</code>
Get child leaf nodes

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [options] | <code>object</code> | <code>{}</code> | Sequelize query options |

<a name="children"></a>

## record.children([depth], [options]) ⇒ <code>Promise.&lt;Array.&lt;Model&gt;&gt;</code>
Get children nodes


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [depth] | <code>int</code> | <code>null</code> | Depth leave blank to get the whole tree |
| [options] | <code>object</code> | <code>{}</code> | Sequelize query options |

<a name="parents"></a>

## record.parents([depth], [options]) ⇒ <code>Promise.&lt;Array.&lt;Model&gt;&gt;</code>
Get parent nodes


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [depth] | <code>int</code> | <code>null</code> | Depth leave blank to get all the parents |
| [options] | <code>object</code> | <code>{}</code> | Sequelize query options |

<a name="prev"></a>

## record.prev() ⇒ <code>Promise.&lt;Model&gt;</code>
Get next sibling node

<a name="next"></a>

## record.next() ⇒ <code>Promise.&lt;Model&gt;</code>
Get previous sibling node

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

<a name="isEqual"></a>

## record.isEqual(node) ⇒ <code>boolean</code>
Test if node is equal target node

| Param | Type | Description |
| --- | --- | --- |
| node | <code>Model</code> | Target node |

