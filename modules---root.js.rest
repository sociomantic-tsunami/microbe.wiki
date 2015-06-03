Microbe Methods
===============

**capitalise**
**capitalize**

Capitalizes every word in a string or an array of strings and returns the type that it was given

.. code:: javascript

    /**
      * @param  {String or Array}        text                string(s) to capitalize
      * 
      * @return {String or Array}                            capitalized string(s)
      */
     
        µ.capitalize( _strings );

        µ.capitalise( _strings );


**extend**

Extends a microbe, object, or array with as many objects or arrays as are passed

.. code:: javascript

    /**
      * @return {Object}
      */

    µ.extend( obj1, obj2, [ obj3, ... ] );

    µ( _selector ).extend( obj1, [ obj2, obj3, ... ] );


**identity**

Returns itself if a value needs to be executed

.. code:: javascript

    /**
      * @param  {any}                    value               any value
      *
      * @return {value}
      */

    µ.identity( value );


**isArray**

Checks if the passed object is an array

.. code:: javascript

    /**
      * @param {Object}
      *
      * @return {Boolean}
      */

    µ.isArray( prop );


**isEmpty**

Checks if the passed object is empty

.. code:: javascript

    /**
      * @param  {Object}                 obj                 object to check
      * 
      * @return {Boolean}                                    empty or not
      */

    µ.isEmpty( obj );


**isFunction**

Checks if the passed parameter is a function

.. code:: javascript

    /**
      * @param  {Object}                 obj                 object to check
      * 
      * @return {Boolean}                                    function or not
      */

    µ.isFunction( obj );


**isObject**
    
Checks if the passed parameter is an object

.. code:: javascript

    /**
      * @param  {Object}                 obj                 object to check
      *
      * @return {Boolean}                                    isObject or not
      */
    
    µ.isObject( obj )


**isUndefined**

.. code:: javascript

    /**
      * @param  {String}                obj                 property
      * @param  {Object}                parent              object to check
      * 
      * @return {Boolean}                                    obj in parent
      */

    µ.isUndefined( obj, parent );


**isWindow**

Checks if the passed parameter equals window

.. code:: javascript

    /**
      * @param  {Object}                 obj                 object to check
      * 
      * @return {Boolean}                                    isWindow or not
      */

    µ.isWindow( obj );


**merge**

Combines microbes or array elements.

.. code:: javascript

    /**
      * @param  {Object or Array}        first               first array or array-like object
      * @param  {Object or Array}        second              second array or array-like object
      * 
      * @return {Object or Array}                            combined arr or obj (based off first)
      */
     
    µ.merge( _obj, _obj2 );

    µ( _selector ).merge( _obj );


**noop**

https://en.wikipedia.org/wiki/Xyzzy_(computing)

.. code:: javascript

    /**
      * @return {void}
      */
     
    µ.noop();


**toString**

Returns the type of Microbe.

.. code:: javascript

    /**
      * @return  {String}
      */

    µ.toString();
    µ( _selector ).toString();


**toArray**

Returns all the elements in an array.

.. code:: javascript

    /**
      * @return  {Array}
      */

    µ.toArray( obj );
    µ( _selector ).toArray();


**typeOf**

Returns the type of the parameter passed to it

.. code:: javascript

    /**
      * @param  {all}                    obj                 parameter to test
      *
      * @return {String}                                     typeof obj
      */

    µ.type( obj );


**xyzzy**

https://en.wikipedia.org/wiki/Xyzzy_(computing)

.. code:: javascript

    /**
      * @return {void}
      */
     
    µ.noop();
