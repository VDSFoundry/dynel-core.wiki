The following code will create a module named PrintModule, which will print a value from supplied configuration data. It then registers the module with the App, and creates 2 instances of the module with different configuration data. When the App is started, each instance of the module will be created and it's start method called, in the order they are created.



    var Module = require('dynel-core').Module;
    var App = require('dynel-core').App;
    
    var PrintModule = Module.extend({
        start: function()
        {
            console.log(this.data.value);
        }
    });
    
    App.registerModule('PrintModule', PrintModule);
    
    App.createModule('PrintModule', { value: 'Hello ' });
    App.createModule('PrintModule', { value: 'World!' });
    
    App.start();
