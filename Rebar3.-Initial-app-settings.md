1. Create app  
$ `rebar3 new release appName`

2. Console output setup.  

___rebar.config___  
add lager dep:
```
{deps, [
    {lager, "3.6.9"}
]}.
```
add options:
```
{erl_opts, [  
    debug_info,  
    {parse_transform, lager_transform}  
]}.
```
get deps:  
$ `rebar3 get-deps`  

___appName.app.src___  
add _lager_ to applications list:  
`{applications, [kernel, stdlib, lager]}.`  

___sys.config___  
Supress debug info while starting $ _rebar3 shell_  
```
{sasl, [
    {errlog_type, error}
  ]},
```

colored output:
```
{lager, [
  {colored, true},
  {lager_console_backend, [{level, info}, {formatter, lager_default_formatter},
  {formatter_config, [time, color, " [",severity,"] ", message, "\e[0m\r\n"]}]}
]}
```
` rebar3 compile`  
`rebar3 shell`  

3. Create supervisors and workers.


