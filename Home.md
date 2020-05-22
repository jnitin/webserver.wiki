Welcome to the Python Webserver wiki!

# Features Supported
1. MultiThreading
2. Persistent Connection
3. Http/1.1
4. GET , HEAD method

# Run webserver

py -3 server.py 8080 2> log.txt

or 

python server.py 8080 2> log.txt

# Test using CuRL

Send a GET request:

    curl -v http://localhost:8080


Send a HEAD request:

    curl -I http://localhost:8080

Send a POST Request

    curl -d "param1=value1&param2=value2" -X POST http://localhost:8080/data

Send a PUT Request

    curl -X PUT -T "/path/to/file" "http://localhost:8080/putupload.tmp"

    or

    curl -X PUT --upload-file test.txt http://localhost:8080

Sending Multiple GET requests

    curl -X GET http://127.0.0.1:8080/ & curl -X GET http://127.0.0.1:8080/ & curl -X GET http://127.0.0.1:8080/ & curl -X GET http://127.0.0.1:8080/

# Platform 

Python 3.8.3

Windows 10
