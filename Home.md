Welcome to the Taskhamut wiki!

Taskhamut: a spin off the legendary Bahamut dragon/deity of mythology and Final Fantasy games.

This is a very simple, dumb project to create a single page task list using Windows App SDK, MVVM, SQLite, Entity Framework Core, Windows Community Toolkit, and Visual Studio 2022 CE.

I am trying to stay true to the basic principle of separation of concerns espoused in MVVM frameworks.  Very independent View and Model parts, and a ViewModel piece in the middle which talks to the Model through its DbContext, and to the View through bindings and commands.

I may use it personally, but have no plans for developing the polish and capabilities you can find in numerous todo/task managers available today.  Look for a working single page app using tabbed navigation and a master-detail view of a list of tasks.

So far I'm attempting to build the master-detail structure myself, but I may switch to the Windows Community Toolkit version for simplicity.  My implementation is running into limitations sending some events from the View to the ViewModel as commands. The trigger approach feels complicated and verbose - messy.  Running events directly to handlers in the VM creates excessive coupling.

Future directions may include using alternate backends like MSSQL and MongoDB; implementing task categories edited with a dropdown checkbox list of categories; enhancing tasks with icons, priorities, due dates, value weights; reward system, aggregate chart; etc.; and implementing some form of popup detail editor.  Then port it to Maui on WASM, Mac, iOS, and Android! (maaaaybe)