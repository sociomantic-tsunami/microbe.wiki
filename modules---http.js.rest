http.js Methods
===============

**http**

.. code:: javascript

    /**
     * http takes as many as necessary parameters, with url being the only required.
     * The return then has the methods .then( _cb ) and .error( _cb )
     *
     * @param {Object}             _parameters          http parameters. possible properties
     *                                                  method, url, data, user, password, headers, async
     * .then()
     *
     * called after http(), http.get(), or http.post(), this is
     * called passing the result as the first parameter to the callback
     *
     * .catch()
     *
     * called after http(), http.get(), or http.post(), this is
     * called passing the error as the first parameter to the callback
     */
    µ.http( _parameters ).then( _cb ).catch( _cb );

    
    /**
     * Syntactic shortcut for simple GET requests
     *
     * @param  {String}             _url                file url
     *
     * @return {Object}                                 contains .then() and .catch()
     */
    µ.http.get( _url ).then( _cb ).catch( _cb );

    /**
     * Syntactic shortcut for simple POST requests
     *
     * @param  {String}             _url                file url
     * @param  {Object or String}   _data               data to post to location
     *
     * @return {Object}                                 contains .then() and .catch()
     */
    µ.http.post( _url, _data ).then( _cb ).catch( _cb );
