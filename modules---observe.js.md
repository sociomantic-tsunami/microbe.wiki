observe.js Methods
==================

get
===

Gets the saved value from each element in the microbe in an array

.. code:: javascript

    /**
     * @param  {String}             _prop               property to get
     * 
     * @return {Array}                                  array of values
     */

    µ( _selector ).get( prop );


observe
=======

Applies a function to an element if it is changed from within microbe

.. code:: javascript
     
    /**
      * @param  {Function}           function            function to apply
      * @param  {String}             _prop               property to observe
      * @param  {Boolean}            _once               bool to trigger auto unobserve
      *
      * @return {Microbe}
      */

    µ( _selector ).observe( prop, func, [ _once ] );

Observe Once
============

Applies a function to an element if it is changed from within µ (once)

.. code:: javascript
    
    /**
     * @param  {Function}           func                function to apply
     * @param  {String}             _prop               property to observe
     *
     * @return {Microbe}
     */

    µ( _selector ).observeOnce( func, _prop );


set
===

Sets the value to the data object in the each element in the microbe 

.. code:: javascript

    /**
     * @param  {String}             prop                property to set
     * @param  {String}             value               value to set to
     *
     * @return {Microbe}
     */

    µ( _selector ).set( prop, value );


unobserve
=========

Stops watching the data changes of a microbe

.. code:: javascript
     
    /**
     * @param   {String}            _prop               property to stop observing
     *
     * @return  {Microbe}
     */

    µ( _selector ).unobserve( _prop );