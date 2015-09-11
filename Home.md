Welcome to the fulfillment_job_service wiki! 
This is the result of the Hackaton for the 10 Pines team

There's a [video](https://www.youtube.com/watch?v=VgDisEJBep8) to explain the worked done here

## Introduction

This project is a prototype to test the ruby barrister gem, which is an implementation of the [Barrister RPC](http://barrister.bitmechanic.com/index.html). 
> Barrister currently provides a way to express a type system for an interface and validate that requests and responses comply with that type system.

There's an heroku instance to play with it [here](https://barrister-fulfillment-service.herokuapp.com/). 

## Advantages
Barrister can bring the following advantages when implementing microservices in Teespring:

* Automatic Documentation: With the IDL, barrister can create 2 files. One will be the json, which will be used by the client and server to validate the contracts that will be used to interact between each other. The 2nd file that is generated is an [html](https://barrister-fulfillment-service.herokuapp.com/interface.html) which clearly defines the interface. 

* Errors are translated automatically to JSON-RPC protocol. JSON-RPC errors have 3 elements:
code - An integer that identifies the error. You can use any numbers you wish. JSON-RPC reservers some negative numbers for internal errors, but if you stick with postitive integers you'll be fine.
message - A human readable string that describes the error
data - An opaque payload that provides more information about the error. If you provide this element, please use primitive types, a list of primitives, or a map of string/primitives. This ensures that the marshaling layer will properly encode the data, as it is not governed by the IDL format.

To test this, you can send a POST request with the following payload:
{
 "jsonrpc": "2.0",
 "method": "FulfillmentJobSystem.show_exception",
    "id": 1
}
And the response will be:
{"jsonrpc":"2.0","error":{"code":-32000,"message":"Unknown error: Esto es una exception!!"},"id":1}

* Barrister performs automatic conversions, based on the interface defined and fails if the value sent cannot be converted to the type defined.

For example, if you send a string value where you should be sending a float:
{
 "jsonrpc": "2.0",
 "method": "FulfillmentJobSystem.create",
 "params": [1, "J1", {"value": "asd"}],
  "id": 1
}
You will get the following error:
{
jsonrpc: "2.0"
error: {
code: -32602
message: "Param[2].value expects type 'float' but got type 'String'"
}-
id: 1
}

 