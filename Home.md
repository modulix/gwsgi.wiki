Welcome to the gwsgi wiki!

![gwsgi architecture](https://raw.githubusercontent.com/modulix/gwsgi/master/doc/gwsgi.png)

When creating your WSGI Python scripts, you can use specific environment variables created by gwsgi :

    wsgi_count
    wsgi_data
    wsgi_header
    wsgi_ip
    wsgi_mime
    wsgi_query
    wsgi_status
    wsgi_XXX

+ wsgi_count : Hits counter
+ wsgi_data : Received data from client when a posting method is requested (not present on GETs)
+ wsgi_header : HTTP Headers to send in the response (default value come from Content-type.json file)
+ wsgi_ip : Client IP (standard REMOTE_ADDR is often proxy one...)
+ wsgi_mime : MIME type requested (file extension part of URL)
+ wsgi_query : Standard QUERY_STRING in JSON format (more easy to use)
+ wsgi_status : HTTP status to send in the response
+ wsgi_XXX : Hits counter for each request method (GET/PUT/POST/DEL...), XXX is the used method.