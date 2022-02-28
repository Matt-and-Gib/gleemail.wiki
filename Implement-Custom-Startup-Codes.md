# How to Implement Custom Startup Codes

Your class must inherit `public StartupCodeHandler`, therefore, you'll need:
* `#include "startupcodehandler.h"` in your header,
* and `#include "include/keyvaluepair.h"` and `#include "include/queue.h"` in your implementation.

You will also need at least one private `const char` in your class to serve as your startup code. Please note, your startup code cannot conflict with an existing startup code (and whichever is registered first will block any duplicates). We recommend the following naming convention:
```c++
private:
const char YOUR_FUNCTIONALITY_STARTUP_CODE = 'z';
```

Finally, your class must have at least one private callback function of type `void` with no parameters. This function will be called when your startup code is detected. Something like:
```c++
private:
void myStartupFunction() {}
```

Next, copy/paste the following **public** functions into your class:

**Declaration**
```c++
void registerNewStartupCodes(Queue<KVPair<const char&, StartupCodeHandlerData* const>>&) override;
void startupCodeReceived(void (StartupCodeHandler::*)(void)) override;
```

**Definition**
```c++
void _YOUR_CLASS_NAME_::registerNewStartupCodes(Queue<KVPair<const char&, StartupCodeHandlerData* const>>& startupCodeHandlers) override {
	startupCodeHandlers.enqueue(new KVPair<const char&, StartupCodeHandlerData* const>(YOUR_FUNCTIONALITY_STARTUP_CODE, new StartupCodeHandlerData(this, reinterpret_cast<void (StartupCodeHandler::*)(void)>(&_YOUR_CLASS_NAME_::myStartupFunction))));
}


void _YOUR_CLASS_NAME_::startupCodeReceived(void (StartupCodeHandler::*memberFunction)(void)) override {
	(this->*(reinterpret_cast<void (_YOUR_CLASS_NAME_::*)(void)>(memberFunction)))();
}
```

With all of that done, you simply need to call `registerNewStartupCodes(startupCodeHandlers);` from an instance of your class in the `setup()` function in main.cpp. When a user enables the Startup Code Prompt via *-A*, then enters the startup code that you specified in your class (`YOUR_FUNCTIONALITY_STARTUP_CODE`), your callback function (`bool myStartupFunction()`) will be called.

## Important Note

`char` 127 is reserved for system use; setting your `const char YOUR_FUNCTIONALITY_STARTUP_CODE` to 127 will result in your handler never being notified.

## Example

**Storage.h**
```c++
#include "startupcodehandler.h"

class Storage final : public StartupCodeHandler {
private:
	const char RESET_STARTUP_CODE = 'R';
	void resetStartupCodeReceived() {return eraseAll(133769);}
...
public:
	void registerNewStartupCodes(Queue<KVPair<const char&, StartupCodeHandlerData* const>>&) override;
	void startupCodeReceived(void (StartupCodeHandler::*)(void)) override;
...
}
```

**Storage.cpp**
```c++
#include "include/keyvaluepair.h"
#include "include/queue.h"

Storage::Storage() : StartupCodeHandler() {
...
}

void Storage::registerNewStartupCodes(Queue<KVPair<const char&, StartupCodeHandlerData* const>>& startupCodeHandlers) {
	startupCodeHandlers.enqueue(new KVPair<const char&, StartupCodeHandlerData* const>(RESET_STARTUP_CODE, new StartupCodeHandlerData(this, reinterpret_cast<void (StartupCodeHandler::*)(void)>(&Storage::resetStartupCodeReceived))));
}


void Storage::startupCodeReceived(void (StartupCodeHandler::*memberFunction)(void)) {
	(this->*reinterpret_cast<void (Storage::*)(void)>(memberFunction))();
}

```

**main.cpp - within setup()**
```c++
case SETUP_LEVEL::STORAGE:
	storage = new Storage;
	storage->registerNewStartupCodes(startupCodeHandlers);
...
break;
```
