# Error Type

## Abstracts

Type of error used in CEB is defined at `error.hpp`. 
A basic error type is `CEB::CEBError`, which has the smallest feature to express errors occuring in CEB.
And there is a support class, `CEB::CEBErrorType`. 
If your project have to more error cases, you can make new error name. 

## How to Use

### Structure

#### CEBError

This is the class to store a error type and the detail.

`CEB::CEBError` has two member variables,
```cpp
CEB::CEBError {
private:
  int status;
  std::string message;
}
```
and a static member variable.
```cpp
CEB::CEBError {
private:
  static std::map<int, std::string> errorTypes.
}
```

* `status` represents the type of error.
* `message` represents the detail of error.
* `errorTypes` is mapping from `status` to the name of the type of error represented by `status`.

For example, `errorTypes[0]` is set to `"No Error"`, in other words, `status == 0` means that there are no error.

#### CEBErrorType

This is a support class to 

`CEB::CEBErrorType` has a member variable.

### Constructor

No initializer means no error.

```cpp
CEB::CEBError err; // No Error
```

Initializing with `int` gives the error a status.

```cpp
CEB::CEBError err(100); // There is a error whose 'status' is valued to 100.
```

Initializing with `int` and `std::string` gives the error a status and a message.

```cpp
CEB::CEBError err(100, "invalid move!"); // 'status' is valued to 100, 'message' is valued to "invalid move!"
```

Also there is copy constructor.

```cpp
CEB::CEBError err1(100, "invalid move!");
CEB::CEBError err2(err1); // same status and message
CEB::CEBError err3 = err1; // smae status and message
```

Also