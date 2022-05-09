# Async Events

Async events enable you to marshal calls from one thread to another for event driven applications. This is particularly important when interacting with the Event Loop functions, but there will be other use cases where it is useful to marshal a call from a thread to the main thread. 

All Event Loop functions (except EventLoop_Stop Function) must be called from the same thread the Event Loop was created on, by default the main thread. Failing to do so, will create undefined and difficult to diagnose bugs in your code.


## Example

## Binding

## Binding functions

## binding handler

## Structs

## Macros

