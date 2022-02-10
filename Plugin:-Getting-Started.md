# Constructing a base

To create the base of the plugin, you can run the following command:\
`make plugin N={name}`

Your sources are generated in `plugins/{name}/`. A makefile is present and directly build the plugin in `server/plugins/{name}.so`

# The PLUGIN macro

The `PLUGIN` macro is the most important thing.\
It's placed on the top of the `main.cpp` file and will define the mandatory values to register the plugin and the symbol to retrive.

It's really easy to use it:\
`PLUGIN({main}, {plugin_id})`

> `{main}`:\
>   It's the main class of your plugin. It should inherit `api/Plugin`.

> `{plugin_id}`:\
>   It's the id of your plugin. It should contains more than 3 lowercase characters, `.` or `_`.
