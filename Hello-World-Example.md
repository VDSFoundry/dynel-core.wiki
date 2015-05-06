The following code extends DynObject to create a class named HelloWorld, with a run method that prints HelloWorld to stdout.


	var DynObject = require('dynel-core').DynObject;
	
	var HelloWorld = DynObject.extend({
		run: function() {
			process.stdout.write('Hello World!');
		}
	});
	
	var hello = new HelloWorld();
	hello.run();


