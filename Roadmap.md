Some things we'd like to get done...

There are some items for the core DeninaSharp library, and some other items for the Episerver implementation (currently the only CMS implementation; see [[Implementations]]). The items for the Episerver implementation are intended to represent progress toward an evolving "standard" for future CMS implementations of Denina.

### Library: More Events
Bindable events for OnFilterStart, OnFilterEnd, OnCommandParse, etc.

### Library: Cache Injection
Currently, all caching is in the HTTP process of the implementation. Allow a cache service to be injected, so it could be cached via some other system if desired.

### Implementation: “Last Known Good” Error Handling
Save the output of a successful execution and persistently cache it, keyed to a hash of the command set. On error, the "last known good" output can be displayed.

### Implementation: Variable Cache Key Generation
Allow cache keys to be varied by username, allowing for user-specific caching.

### Implementation: Milestone Cache Invalidation
Allow methods to expire the cache at specific time milestones. For example: at the top of every hour, at midnight, etc.

### Implementation: Proactive Cache Invalidation
Provide an URL endpoint by which a process can make an HTTP request to specifically invalidate cache. So an external process that updates some resource can ping a URL, invalidate cache, and force Denina scripts to execute "fresh" next time they're called.

### Library and Implementation: Script Inclusion
Provide a filter which calls another script entirely and executes it, based on the current input text and variable set, returning the result for output and continued execution. The library would need a way to call for a script load using a string key. The implementation would need to provide code (a delegate of some kind) to locate this script in whatever store (file system, CMS repository) and return it to be executed.

### Library: Script Execution Limits
Allow specification of an execution limit (in milliseconds, for example), after which a pipeline aborts or throws a (catchable)  exception.

### Library: Filter Aliasing with Default Arguments
Allow specification of custom filter names which inject default arguments or invoked "canned" commands (ex: `CustomerDatabase.Query` might transparently call `Sql.GetXml` using a hard-coded connection string argument behind-the-scenes.)

### Library: Filter Caching
Allow caching of filter output keyed to a hash of input text and commands, allowing for the quicker execution of filters with known input. This could be used in situations where a specific filter might make an HTTP call (for example) to a resource known to only update once an hour.

### Library: Parser Injection
Allow for the injection of custom command parsers, to allow for completely different command parsing, or for the "wrapping" of the current command parser, which would allow changes to the command string prior to parse, and/or changes to the resulting command objects after parse.