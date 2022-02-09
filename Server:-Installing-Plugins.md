You can add plugins in the irc. These plugins are `.so` files.

To add a plugin, edit the `main.cpp` file and insert this line under `vector<string> files;`:\
`files.push_back("plugin.so");`

Then run the `make` command.

> The loading of plugins should evolve in future updates.

Next, place the plugin in the server's `plugins` folder. If it doesn't exists, you can create it manually.
