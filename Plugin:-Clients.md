A `Client` is an entity, mainly used by [users](https://github.com/MauriceNDS/ft_irc/wiki/Plugin%3A-Users).

It contains a `Connection` instance which is the network part of the user.

Each client have a default overridable `send` function using `Connection::send`.
