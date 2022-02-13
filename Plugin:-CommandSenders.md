A "command sender" is a class that implements two functions, inherited from `CommandSender`: `getSenderName()` and `send(const string& message)`.

A `CommandSender` can be used as a dispatcher, like `Channel` which broadcast the message to everyone on it.
