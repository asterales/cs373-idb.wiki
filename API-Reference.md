# Introduction

This section provides documentation for the RESTful API. If a request body is needed, it should be in JSON format. Upon success, each API endpoint returns a response body in JSON format with one of the following status codes: 200 (OK), 201 (Created), 204 (No Content).

The API interacts with a MySQL database. The API was written using SQLAlchemy ORM. Raw MySQL queries are used for some more complex aggregation, but use the SQLAlchemy text() function for sanitation purposes. This protects our API for MySQL injections. We use our API at startup to initially populate our database.

[API Documentation on Apiary](http://docs.icdb.apiary.io/)

# Countries
* [Create](https://github.com/asterales/cs373-idb/wiki/Country-API-Reference#create)
* [List](https://github.com/asterales/cs373-idb/wiki/Country-API-Reference#list)
* [Get](https://github.com/asterales/cs373-idb/wiki/Country-API-Reference#get)
* [Update](https://github.com/asterales/cs373-idb/wiki/Country-API-Reference#update)
* [Remove](https://github.com/asterales/cs373-idb/wiki/Country-API-Reference#remove)


# Regions
* [Create](https://github.com/asterales/cs373-idb/wiki/Region-API-Reference#create)
* [List](https://github.com/asterales/cs373-idb/wiki/Region-API-Reference#list)
* [Get](https://github.com/asterales/cs373-idb/wiki/Region-API-Reference#get)
* [Update](https://github.com/asterales/cs373-idb/wiki/Region-API-Reference#update)
* [Remove](https://github.com/asterales/cs373-idb/wiki/Region-API-Reference#remove)

# Languages
* [Create](https://github.com/asterales/cs373-idb/wiki/Language-API-Reference#create)
* [List](https://github.com/asterales/cs373-idb/wiki/Language-API-Reference#list)
* [Get](https://github.com/asterales/cs373-idb/wiki/Language-API-Reference#get)
* [Update](https://github.com/asterales/cs373-idb/wiki/Language-API-Reference#update)
* [Remove](https://github.com/asterales/cs373-idb/wiki/Language-API-Reference#remove)

# Currency
* [Create](https://github.com/asterales/cs373-idb/wiki/Currency-API-Reference#create)
* [List](https://github.com/asterales/cs373-idb/wiki/Currency-API-Reference#list)
* [Get](https://github.com/asterales/cs373-idb/wiki/Currency-API-Reference#get)
* [Update](https://github.com/asterales/cs373-idb/wiki/Currency-API-Reference#update)
* [Remove](https://github.com/asterales/cs373-idb/wiki/Currency-API-Reference#remove)