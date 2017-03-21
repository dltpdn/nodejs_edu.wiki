## 사전 설치 사항
* VisualStudio (Windows 기준)
* Python 2.7
* https://github.com/nodejs/node-gyp#installation

```sh
npm install -g node-gyp
```

```sh
node-gyp configure --msvs_version=2015
```

```sh
node-gyp build --msvs_version=2015
```
## 실습(NodeJs 4.4.0 기준)
* https://v8docs.nodesource.com/node-4.2/
* project 생성 :  addon

### 속성(문자열)
* hello.cc
```cpp
#include <node.h>
#include <v8.h>

using namespace v8;

void init(Local<Object> exports) {
   Isolate* isolate = exports->GetIsolate();
   exports->Set(String::NewFromUtf8(isolate, "prop"), String::NewFromUtf8(isolate,"hello" ));
}
NODE_MODULE(hello, init)
```

* binding.gyp
```json
{
  "targets": [
    {
      "target_name": "hello",
      "sources": [ "hello.cc" ]
    }
  ]
}
```

* hello.js
```js
var addon = require('./build/Release/hello' );

console.log(addon.prop);
```

### 메서드 
* hello.cc

```cpp
#include <node.h>
#include <v8.h>

using namespace v8;

void Method( const FunctionCallbackInfo<Value>& args) {
  Isolate* isolate = args.GetIsolate();
  args.GetReturnValue().Set(String::NewFromUtf8(isolate, "world"));
}

void init(Local<Object> exports) {
        Isolate* isolate = exports->GetIsolate();
  exports->Set(String::NewFromUtf8(isolate, "prop"), String::NewFromUtf8(isolate,"hello" ));
  NODE_SET_METHOD(exports, "method", Method);
}
NODE_MODULE(hello, init)
```

* hello.js
```js
var addon = require('./build/Release/hello' );
console.log(addon);
console.log(addon.prop); // 'world'
console.log(addon.method());
```

### Paramter와  리턴 값이 있는 메서드
* hello.cc
```cpp
void Add( const FunctionCallbackInfo<Value>& args) {
  Isolate* isolate = args.GetIsolate();

  if (args.Length() < 2) {
    isolate->ThrowException(Exception::TypeError(
        String::NewFromUtf8(isolate, "Wrong number of arguments")));
    return;
  }

  if (!args[0]->IsNumber() || !args[1]->IsNumber()) {
    isolate->ThrowException(Exception::TypeError(
        String::NewFromUtf8(isolate, "Wrong arguments")));
    return;
  }

  double value = args[0]->NumberValue() + args[1]->NumberValue();
  Local<Number> num = Number::New(isolate, value);

  args.GetReturnValue().Set(num);
}

void init(Local<Object> exports) {
        Isolate* isolate = exports->GetIsolate();
  exports->Set(String::NewFromUtf8(isolate, "prop"), String::NewFromUtf8(isolate,"hello" ));
  NODE_SET_METHOD(exports, "method", Method);
  NODE_SET_METHOD (exports, "add" , Add);
}
```

* hello.js
```js 
var addon = require( './build/Release/hello');
console.log("addon.add(3,5):" + addon.add(3,5));
```

### callback 함수
* hello.cc
```cpp
void RunCallback( const FunctionCallbackInfo<Value>& args) {
  Isolate* isolate = args.GetIsolate();
  Local<Function> cb = Local<Function>::Cast(args[0]);
  const unsigned argc = 1;
  Local<Value> argv[argc] = { String::NewFromUtf8(isolate, "hello world") };
  cb->Call(Null(isolate), argc, argv);
}
void init(Local<Object> exports) {
        Isolate* isolate = exports->GetIsolate();
  exports ->Set(String::NewFromUtf8(isolate, "prop" ), String::NewFromUtf8(isolate,"hello" ));
  NODE_SET_METHOD(exports , "method" , Method);
  NODE_SET_METHOD(exports , "add" , Add);
  NODE_SET_METHOD(exports , "callback" , RunCallback);
}
```


* hello.js
```js
var addon = require('./build/Release/hello' );

addon.callback(function(msg){
       console.log(msg);
});
```

### 객체  생성 반환
* hello.cc
```cpp
void CreateObject( const FunctionCallbackInfo<Value>& args) {
  Isolate* isolate = args.GetIsolate();

  Local<Object> obj = Object::New(isolate);
  obj->Set(String::NewFromUtf8(isolate, "msg "), args[0]->ToString());

  args.GetReturnValue().Set(obj);
}
void init(Local<Object> exports) {
        Isolate* isolate = exports->GetIsolate();

  NODE_SET_METHOD(exports, "createObject", CreateObject);
}
```


* hello.js
```js
var addon = require('./build/Release/hello' );


var obj = addon.createObject("hello node" );
console.log(obj.msg);
```

### 함수 생성 반환
* hello.cc
```cpp
void MyFunction( const FunctionCallbackInfo<Value>& args) {
  Isolate* isolate = args.GetIsolate();
  args.GetReturnValue().Set(String::NewFromUtf8(isolate, "native function"));
}

void CreateFunction( const FunctionCallbackInfo<Value>& args) {
  Isolate* isolate = args.GetIsolate();

  Local<FunctionTemplate> tpl = FunctionTemplate::New(isolate, MyFunction);
  Local<Function> fn = tpl->GetFunction();

  fn->SetName(String::NewFromUtf8(isolate, "theFunction"));

  args.GetReturnValue().Set(fn);
}
void init(Local<Object> exports) {
        Isolate* isolate = exports->GetIsolate();
  exports->Set(String::NewFromUtf8(isolate, "prop"), String::NewFromUtf8(isolate,"hello" ));
  NODE_SET_METHOD(exports, "createFunction", CreateFunction);
}
```

* hello.js
```js
var addon = require('./build/Release/hello');
var fn = addon.createFunction();
console.log(fn.name + ":" + fn ());
```

### C++ 객체 생성

* myobject.h
```c
#ifndef MYOBJECT_H
#define MYOBJECT_H

#include <node.h>
#include <node_object_wrap.h>


class MyObject : public node::ObjectWrap {
 public:
  static void Init(v8::Local<v8::Object> exports);

 private:
  explicit MyObject(double value = 0);
  ~MyObject ();

  static void New(const v8::FunctionCallbackInfo<v8::Value>& args);
  static void PlusOne( const v8::FunctionCallbackInfo<v8::Value>& args);
  static v8::Persistent<v8::Function> constructor;
  double value_;
};


#endif
```

* myobject.cc
```cpp
#include "myobject.h"

using namespace v8;


Persistent<Function> MyObject::constructor;

MyObject::MyObject (double value) :
              value_(value) {
}

MyObject::~MyObject () {
}

void MyObject::Init(Local<Object> exports) {
       Isolate* isolate = exports->GetIsolate();

       Local < FunctionTemplate > tpl = FunctionTemplate::New(isolate, New);
       tpl->SetClassName(String::NewFromUtf8(isolate, "MyObject"));
       tpl->InstanceTemplate()->SetInternalFieldCount(1);

       NODE_SET_PROTOTYPE_METHOD(tpl, "plusOne", PlusOne);

       constructor.Reset(isolate, tpl->GetFunction());
       exports->Set(String::NewFromUtf8(isolate, "MyObject"), tpl->GetFunction());
}

void MyObject::New( const FunctionCallbackInfo<Value>& args) {
       Isolate* isolate = args.GetIsolate();

        if (args.IsConstructCall()) {
               double value = args[0]->IsUndefined() ? 0 : args[0]->NumberValue();
              MyObject* obj = new MyObject(value);
              obj->Wrap(args.This());
              args.GetReturnValue().Set(args.This());
       } else {
               const int argc = 1;
              Local<Value> argv[argc] = {args[0]};
              Local < Function > cons = Local < Function
                           > ::New(isolate, constructor);
              args.GetReturnValue().Set(cons->NewInstance(argc, argv));
       }
}

void MyObject::PlusOne( const FunctionCallbackInfo<Value>& args) {
       Isolate* isolate = args.GetIsolate();

       MyObject* obj = ObjectWrap::Unwrap < MyObject > (args.Holder());
       obj->value_ += 1;

       args.GetReturnValue().Set(Number::New(isolate, obj->value_));
}
//}
```

* hello.cc
```cpp
#include "myobject.h"

void init(Local<Object> exports) {
        Isolate* isolate = exports->GetIsolate();
  exports->Set(String::NewFromUtf8(isolate, "prop"), String::NewFromUtf8(isolate,"hello" ));

  MyObject ::Init(exports);
}
```

* binding.gyp
```json
{
  "targets": [
    {
      "target_name": "hello",
      "sources": [ "hello.cc", "myobject.cc" ]
    }
  ]
}
```

* hello.js
```js
var obj = new addon.MyObject(10);
console.log(obj.plusOne());
```
