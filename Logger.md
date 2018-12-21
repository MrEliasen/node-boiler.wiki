The logger gives a simple interface for you to, well, log information to file and console.

The following methods are available on the logger object:

| Method | Parameters | Output |
| --- | --- | --- |
| `.info(..)` | __Mixed__, arrays, object, strings, Error objects etc | File & Console |
| `.warn(..)` | __Mixed__, arrays, object, strings, Error objects etc | File & Console |
| `.error(..)` | __Mixed__, arrays, object, strings, Error objects etc | File & Console |
| `.notification(..)` | __String__, This is purely for logging to the console in a different colour. Should only be used for string messages which should NOT be logged to file | Console |