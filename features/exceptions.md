Partial support for exceptions. Following types of exceptions can be handled:

* JavaScript exceptions - thrown by native JavaScript methods,
	* this include AJAX calls exceptions (timeouts, non 200 return code, invalid JSON parsing)
* .NET client-side exceptions - thrown using throw keyword,
* .NET server-side exceptions - thrown by methods invoked at server.

## Limitations

### Exception handling clauses ingore exception types.

In following example `catch` block catches all exceptions.

	try{
	  ...
	} catch(IOException e) {
	  ...
	}


### Only first catch is compiled.

In following example only clause for ExceptionType1 is compiled (and it catches all exceptions).

	try {
	  ...
	} catch(ExceptionType1 e) {
	  ...
	} catch(ExceptionType2 e) {
	  ...
	} catch {
	  ...
	} finally {
	  ...
	}

## Examples

Catching server-side exceptions:

	[RunAt(RunAt.Server, HideExceptionMessage = true)]
	public static void Throw1() {
		throw new Exception("Error message");
	}

	[RunAt(RunAt.Server)]
	public static void Throw2() {
		throw new Exception("Error message");
	}

No other fields than message are copied to the client. When HideExceptionMessage is present, even message isn't copied.

Also type of Exception is hidden. (All exceptions are *repackaged* to standard Exception.)
