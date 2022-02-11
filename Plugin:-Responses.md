Responses are used to comunicate with every `CommandSender`.\
Some default responses are defined in `api/ResponseTypes.hpp`, but you can define your own responses.

To create a custom response, create a `ResponseSpec` like this :
```c++
ResponseSpec(const string& command, const string& args = "");
ResponseSpec(int response,          const string& args = "");
```
The template represents all the arguments of the command (as defined in RFC, a Response is a Command).\
You can add placeholders in the template using `<{...}>`.

If you want to build the response into a string, simply use the paranthesis overload of the `ResponseSpec` class.
```c++
string operator()() const;
string operator()(const char *args...) const;
string operator()(const CommandSender& sender) const;
string operator()(const CommandSender& sender, const char *args...) const;
```

By default, the prefix of the command will be the `sender.getSenderName()` (or the `Irc::getInstance().getServer().getSenderName()` for the two first versions), but you can use the `anonymous` function if you want the `:anonymous` prefix.
```c++
string anonymous() const;
string anonymous(const char *args...) const;
```
