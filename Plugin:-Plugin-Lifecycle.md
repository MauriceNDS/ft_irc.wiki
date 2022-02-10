Lot of functions are avaliable in the main class of your plugin:

> `construct()`\
> &nbsp;&nbsp;&nbsp;&nbsp;At this step `Irc::getInstance()` is avaliable.

> `preInit()`\
> &nbsp;&nbsp;&nbsp;&nbsp;During this state, the plugin gets ready for initialization.

> `init()`\
> &nbsp;&nbsp;&nbsp;&nbsp;During this state, the plugin should finish any work needed in order to be functional.

> `postInit()`\
> &nbsp;&nbsp;&nbsp;&nbsp;By this state, [inter-plugin communication](https://github.com/MauriceNDS/ft_irc/wiki/Plugin%3A-Plugins-Communication) should be ready to occur. Plugins providing an API should be ready to accept basic requests.

> `serverAboutToStart()`\
> &nbsp;&nbsp;&nbsp;&nbsp;The server instance exists, but no socket is created yet.

> `serverStarted()`\
> &nbsp;&nbsp;&nbsp;&nbsp;The server socker exists, the server is empty.

> `serverStopping()`\
> &nbsp;&nbsp;&nbsp;&nbsp;This function is called just before kicking everyone. Plugins providing an API should continue to accept requests.

> `serverStopped()`\
> &nbsp;&nbsp;&nbsp;&nbsp;Once this event has finished executing, irc will shut down. No further interaction with the server or other plugins should be attempted at this point.

