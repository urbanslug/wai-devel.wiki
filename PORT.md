PORT is the environment variable which you can use to give wai-devel the port which you want to see your application on. It's that simple.

Naturally wai-devel will actually run your application on a different port but reverse proxy it to the value you have provided in PORT. If not specified it assumes PORT is 3000.