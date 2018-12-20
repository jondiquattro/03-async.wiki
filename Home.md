Error first callBack
	The first argument is the error
	Second argument is for successful response data and error will be set to null
	
Async lets you use multiple callBacks at once

	Callbacks are passed to a function and after the action is finished the cb is called with the result
Promises
	promise.resolve can be used to force a promise which will only return when the promise is completed.

I think that the reason the lab isn't working is because I need to create a promise somewhere. I am using a call back that check for an error and returns the data if there is no error. This is working fine when I call the function, but when I call it from another function the promise is not being resolved.