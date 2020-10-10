# Getting records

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
<dt><a href="#leaves">record.leaves([options])</a> ⇒ <code>Promise.&lt;Array.&lt;Model&gt;&gt;</code></dt>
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
