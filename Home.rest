```/**
 * µ constructor
 *
 * builds the µ object
 *
 * @return µ
 */
var Microbe = function( selector, scope, elements )
```

```
/**
 * Add Class
 *
 * Method adds the given class from the current object or the given element.
 *
 * @param   _class      string       class to add
 * @param   _el         HTMLELement  element to modify (optional)
 *
 * @return  Microbe
 */
addClass : function( _class, _el )
```

```
/**
 * Append Element
 *
 * @param  {[type]} _ele    [description]
 * @param  {[type]} _parent [description]
 * @return {[type]}         [description]
 */
append : function( _el, _parent )
```

```
 /**
 * Alter/Get Attribute
 *
 * Changes the attribute by writing the given property and value to the
 * supplied elements. (properties should be supplied in javascript format).
 * If the value is omitted, simply returns the current attribute value  of the
 * element.
 *
 * @param   _attribute  string           JS formatted CSS property
 * @param   _el         HTMLELement      element to modify (optional)
 * @param   _value      string           CSS value (optional)
 *
 * @return  mixed ( Microbe or string or array of strings)
 */
attr : function ( _attribute, _value, _el)
```

```
 /**
 * Bind Events
 *
 * Methods binds an event to the HTMLElements of the current object or to the
 * given element.
 *
 * @param   _event      string          HTMLEvent
 * @param   _callback   function        callback function
 * @param   _el         HTMLELem```
 ent     element to modify```
  (optional)
 *
 * @return  Microbe
 */
bind : function ( _event, _callback, _el )
```

```
/**
 * Get Children
 *
 * gets an array or all the given element's children
 *
 * @param  {[type]} _el [description]
 * @return {[type]}     [description]
 */
children : function( _el )
```

```
/**
 * Create Element
 *
 * Method creates a Microbe from an element or a new element of the passed string, and
 * returns the Microbe
 *
 * @param   _el         HTMLELement     element to create
 *
 * @return  Microbe
 */
create : function ( _el )
```

```
/**
 * Alter/Get CSS
 *
 * Changes the CSS by writing the given property and value inline to the
 * supplied elements. (properties should be supplied in javascript format).
 * If the value is omitted, simply returns the current css value of the element.
 *
 * @param   _property   string          CSS property
 * @param   _el         HTMLELement     element to modify (optional)
 * @param   _value      string          CSS value (optional)
 *
 * @return  mixed ( Microbe or string or array of strings)
 */
css : function ( _property, _value, _el)
```

```
/**
 * For each
 *
 * Methods iterates through all the elements an execute the function on each of```

 * them
 *
 * @return  Array
 */
each : function( _callback )
```

```
/**
 * Get First Element
 *
 * Methods gets the first HTML Elements of the current object, and wrap it in
 * Microbe for chaining purpose.
 *
 * @return  Microbe
 */
first : function ()
```

```
/**
 * Get value
 *
 * gets the element in the appropriate index
 *
 * @param  {element object or array} _el object to find the index of (optional)
 * @return {array}                       array of indexes
 */
get : function( index )
```

```
/**
 * Get Parent Index
 *
 * gets the index of the item in it's parentNode's children array
 *
 * @param  {element object or array} _el object to find the index of (optional)
 * @return {array}                       array of indexes
 */
getParentIndex : function( _el )
```

```
/**
 * Has Class
 *
 * Method checks if the current object or the given element has the given class
 *
 * @param   _class      string       class to check
 * @param   _el         HTMLELement  element to modify (optional)
 *
 * @return  Microbe
 */
hasClass : function( _class, _el )
```

```
/**
 * Alter/Get inner HTML
 *
 * Changes the innerHtml to the supplied string.
 * If the value is omitted, simply returns the current inner html value of the element.
 *
 * @param   _value      string          html value (optional)
 * @param   _el         HTMLELement     element to modify (optional)
 *
 * @return  mixed ( Microbe or string or array of strings)
*/
html : function ( _value, _el)
```

```
/** 
 * Index of
 *
 * 
 *
 * @return {void}
 */
indexOf : function( _el )
```

```
/**
 * Insert After
 *
 * Inserts the given element after each of the elements given (or passed through this).
 * if it is an elemnet it is wrapped in a microbe object.  if it is a string it is created
 *
 * @example µ( '.elementsInDom' ).insertAfter( µElementToInsert )
 *
 * @param  {object or string} _elAfter element to insert
 * @param  {object} _el      element to insert after (optional)
 *
 * @return Microbe
 */
insertAfter : function( _elAfter, _el )
```

```
/**
 * Get Last Element
 *
 * Methods gets the last HTML Elements of the current object, and wrap it in
 * Microbe for chaining purpose.
 *
 * @return  Microbe
 */
last : function ()
```

```
map : function( callback )
```

```
/**
 * Get Parent
 *
 * sets all elements in µ to their parent nodes
 *
 * @param  {[type]} _el [description]
 * @return {[type]}     [description]
 */
parent : function( _el )
```

```
/**
 * Remove Element
 *
 * removes an element or elements from the dom
 *
 * @param  {[type]} _el [description]
 * @return {[type]}     [description]
 */
remove : function( _el )
```

```
/**
 * Remove Class
 *
 * Method removes the given class from the current object or the given element.
 *
 * @param   _class      string       class to remove
 * @param   _el         HTMLELement  element to modify (optional)
 *
 * @return  Microbe
 */
removeClass : function( _class, _el )
```

```
/**
 * Splice
 *
 *
 *
 */
splice : function( _start, _end )
```

```
/**
 * Alter/Get inner Text
 *
 * Changes the inner text to the supplied string.
 * If the value is
 * If the value is omitted, simply returns the current inner html value of the element.
 *
 * @param   _value      string          Text value (optional)
 * @param   _el         HTMLELement     element to modify (optional)
 *
 * @return  mixed ( Microbe or string or array of strings)
 */
text : function ( _value, _el)
```

```
/**
 * To array
 *
 * Methods returns all the elements in an array.
 *
 * @return  Array
 */
toArray : function( _el )
```

```
/**
 * Toggle Class
 *
 * Methods calls removeClass or removeClass from the current object or given
 * element.
 *
 * @param   _class      string       class to add
 * @param   _el         HTMLELement  element to modify (optional)
 *
 * @return  Microbe
 */
toggleClass : function ( _class, _el )
```

```
/**
 * To String
 *
 * Methods returns the type of Microbe.
 *
 * @return  string
 */
toString : function()
```

```
/**
 * Unbind Events
 *
 * Methods binds an event to the HTMLElements of the current object or to the
 * given element.
 *
 * @param   _event      string          HTMLEvent
 * @param   _callback   function        callback function
 * @param   _el         HTMLELem```
 ent     element to modify```
  (optional)
 *
 * @return  Microbe
 */
unbind : function ( _event, _callback, _el )
```

```
/**
 * http
 *
 * 
 *
 * @package Microbe
 */
http :

then: function( _cb )

catch: function( _cb )
```
