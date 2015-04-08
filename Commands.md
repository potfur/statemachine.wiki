# Commands

When [[event|Events]] is triggered something happens - mails are sent, invoices are being generated and so on.
All that behaviour happens inside commands.

Commands are represented by anything that can be called `callable` - closures, functions, classes...
 
```php
	function(PayloadInterface $payload) {
		// here be dragons
		return true;
	}
```

Just like in above example, command receives [[payload|Payload]] as only argument and returns `boolean`.
Command body can do anything, as long as it returns mentioned `boolean` value.

When command returns `true` it means that next command can be executed. This will happen until all commands are executed or one of them returns `false`.
 If all returned `true` context will be moved to `targetState`.
 When command returns `false`, execution is stopped and context is moved to `errorState`.
