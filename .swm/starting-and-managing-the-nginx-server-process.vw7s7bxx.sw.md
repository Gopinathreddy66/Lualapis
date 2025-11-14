---
title: Starting and managing the Nginx server process
---
This document describes the flow of starting and managing the Nginx server process. It ensures the Nginx executable is found, prepares log files, sets the root path based on configuration, and executes the start command with the appropriate flags, optionally running in the background. The flow returns the result of the execution command.

```mermaid
flowchart TD
  node1["Starting and managing the Nginx server process
(Starting and managing the Nginx server process)"]:::HeadingStyle
  node1 --> node2["Prepare log files
(Starting and managing the Nginx server process)"]:::HeadingStyle
  node2 --> node3["Set root path based on configuration
(Starting and managing the Nginx server process)"]:::HeadingStyle
  node3 --> node4{"Run Nginx in background?
(Starting and managing the Nginx server process)"}:::HeadingStyle
  node4 -->|"Yes"| node5["Execute Nginx start command with background flag
(Starting and managing the Nginx server process)"]:::HeadingStyle
  node4 -->|"No"| node6["Execute Nginx start command in foreground
(Starting and managing the Nginx server process)"]:::HeadingStyle
  node5 --> node7["Return execution result
(Starting and managing the Nginx server process)"]:::HeadingStyle
  node6 --> node7

  click node1 goToHeading "Starting and managing the Nginx server process"
  click node2 goToHeading "Starting and managing the Nginx server process"
  click node3 goToHeading "Starting and managing the Nginx server process"
  click node4 goToHeading "Starting and managing the Nginx server process"
  click node5 goToHeading "Starting and managing the Nginx server process"
  click node6 goToHeading "Starting and managing the Nginx server process"
  click node7 goToHeading "Starting and managing the Nginx server process"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

# Where is this flow used?

This flow is used multiple times in the codebase as represented in the following diagram:

(Note - these are only some of the entry points of this flow)

```mermaid
graph TD;
      0f97f16f7f3a822611c167304090d33f68e8d98d715f9799532496d53042dd77(lapis/cmd/actions.lua::server) --> 20e8f11e19e45ed829406ba6afd751bea305ca8e133f9e000219e3d2fc6179ff(lapis/cmd/nginx.lua::start_nginx):::mainFlowStyle

1513dd2809df4114d1a7f6c067083050838415786bcdbedd671d84af5b0f7fae(lapis/cmd/actions.lua::new) --> 20e8f11e19e45ed829406ba6afd751bea305ca8e133f9e000219e3d2fc6179ff(lapis/cmd/nginx.lua::start_nginx):::mainFlowStyle

b6faffefb29b68c37330adc17034cc295d632058f3fa51e9ed852632d0ea391a(lapis/cmd/attached_server.lua::start) --> 20e8f11e19e45ed829406ba6afd751bea305ca8e133f9e000219e3d2fc6179ff(lapis/cmd/nginx.lua::start_nginx):::mainFlowStyle

090dcac3317b835a4f8bdedba61161687ebb53b2f38a7525679acad62a50f719(lapis/cmd/attached_server.lua::detach) --> 20e8f11e19e45ed829406ba6afd751bea305ca8e133f9e000219e3d2fc6179ff(lapis/cmd/nginx.lua::start_nginx):::mainFlowStyle

a5db74590e0f9f52eb3260787b35b190675204411aa0c0cba1612d1ec5acdcf3(lapis/cmd/attached_server.lua::exec) --> 20e8f11e19e45ed829406ba6afd751bea305ca8e133f9e000219e3d2fc6179ff(lapis/cmd/nginx.lua::start_nginx):::mainFlowStyle


classDef mainFlowStyle color:#000000,fill:#7CB9F4
classDef rootsStyle color:#000000,fill:#00FFF4
classDef Style1 color:#000000,fill:#00FFAA
classDef Style2 color:#000000,fill:#FFFF00
classDef Style3 color:#000000,fill:#AA7CB9

%% Swimm:
%% graph TD;
%%       0f97f16f7f3a822611c167304090d33f68e8d98d715f9799532496d53042dd77(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::server) --> 20e8f11e19e45ed829406ba6afd751bea305ca8e133f9e000219e3d2fc6179ff(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/nginx.lua" pos="41:1:1" line-data="    start_nginx = function(self, background)">`start_nginx`</SwmToken>):::mainFlowStyle
%% 
%% 1513dd2809df4114d1a7f6c067083050838415786bcdbedd671d84af5b0f7fae(<SwmPath>[lapis/cmd/actions.lua](lapis/cmd/actions.lua)</SwmPath>::new) --> 20e8f11e19e45ed829406ba6afd751bea305ca8e133f9e000219e3d2fc6179ff(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/nginx.lua" pos="41:1:1" line-data="    start_nginx = function(self, background)">`start_nginx`</SwmToken>):::mainFlowStyle
%% 
%% b6faffefb29b68c37330adc17034cc295d632058f3fa51e9ed852632d0ea391a(<SwmPath>[lapis/cmd/attached_server.lua](lapis/cmd/attached_server.lua)</SwmPath>::start) --> 20e8f11e19e45ed829406ba6afd751bea305ca8e133f9e000219e3d2fc6179ff(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/nginx.lua" pos="41:1:1" line-data="    start_nginx = function(self, background)">`start_nginx`</SwmToken>):::mainFlowStyle
%% 
%% 090dcac3317b835a4f8bdedba61161687ebb53b2f38a7525679acad62a50f719(<SwmPath>[lapis/cmd/attached_server.lua](lapis/cmd/attached_server.lua)</SwmPath>::detach) --> 20e8f11e19e45ed829406ba6afd751bea305ca8e133f9e000219e3d2fc6179ff(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/nginx.lua" pos="41:1:1" line-data="    start_nginx = function(self, background)">`start_nginx`</SwmToken>):::mainFlowStyle
%% 
%% a5db74590e0f9f52eb3260787b35b190675204411aa0c0cba1612d1ec5acdcf3(<SwmPath>[lapis/cmd/attached_server.lua](lapis/cmd/attached_server.lua)</SwmPath>::exec) --> 20e8f11e19e45ed829406ba6afd751bea305ca8e133f9e000219e3d2fc6179ff(<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>::<SwmToken path="lapis/cmd/nginx.lua" pos="41:1:1" line-data="    start_nginx = function(self, background)">`start_nginx`</SwmToken>):::mainFlowStyle
%% 
%% 
%% classDef mainFlowStyle color:#000000,fill:#7CB9F4
%% classDef rootsStyle color:#000000,fill:#00FFF4
%% classDef Style1 color:#000000,fill:#00FFAA
%% classDef Style2 color:#000000,fill:#FFFF00
%% classDef Style3 color:#000000,fill:#AA7CB9
```

# Starting and managing the Nginx server process

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start nginx server"]
    click node1 openCode "lapis/cmd/nginx.lua:41:63"
    node1 --> node2{"Is nginx executable found?"}
    click node2 openCode "lapis/cmd/nginx.lua:45:48"
    node2 -->|"No"| node3["Return error #quot;can't find nginx#quot;"]
    click node3 openCode "lapis/cmd/nginx.lua:46:47"
    node2 -->|"Yes"| node4["Prepare log files"]
    click node4 openCode "lapis/cmd/nginx.lua:49:51"
    node4 --> node5{"Is base_path absolute?"}
    click node5 openCode "lapis/cmd/nginx.lua:52:57"
    node5 -->|"Yes"| node6["Set root path as base_path"]
    click node6 openCode "lapis/cmd/nginx.lua:53:54"
    node5 -->|"No"| node7["Set root path as current directory + base_path"]
    click node7 openCode "lapis/cmd/nginx.lua:55:56"
    node6 --> node8{"Run nginx in background?"}
    node7 --> node8
    click node8 openCode "lapis/cmd/nginx.lua:59:61"
    node8 -->|"Yes"| node9["Execute nginx start command with background flag"]
    click node9 openCode "lapis/cmd/nginx.lua:60:62"
    node8 -->|"No"| node10["Execute nginx start command in foreground"]
    click node10 openCode "lapis/cmd/nginx.lua:62:62"
    node9 --> node11["Return execution result"]
    node10 --> node11
    click node11 openCode "lapis/cmd/nginx.lua:62:63"
    
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1["Start nginx server"]
%%     click node1 openCode "<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>:41:63"
%%     node1 --> node2{"Is nginx executable found?"}
%%     click node2 openCode "<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>:45:48"
%%     node2 -->|"No"| node3["Return error #quot;can't find nginx#quot;"]
%%     click node3 openCode "<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>:46:47"
%%     node2 -->|"Yes"| node4["Prepare log files"]
%%     click node4 openCode "<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>:49:51"
%%     node4 --> node5{"Is <SwmToken path="lapis/cmd/nginx.lua" pos="30:3:3" line-data="      self.base_path = p">`base_path`</SwmToken> absolute?"}
%%     click node5 openCode "<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>:52:57"
%%     node5 -->|"Yes"| node6["Set root path as <SwmToken path="lapis/cmd/nginx.lua" pos="30:3:3" line-data="      self.base_path = p">`base_path`</SwmToken>"]
%%     click node6 openCode "<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>:53:54"
%%     node5 -->|"No"| node7["Set root path as current directory + <SwmToken path="lapis/cmd/nginx.lua" pos="30:3:3" line-data="      self.base_path = p">`base_path`</SwmToken>"]
%%     click node7 openCode "<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>:55:56"
%%     node6 --> node8{"Run nginx in background?"}
%%     node7 --> node8
%%     click node8 openCode "<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>:59:61"
%%     node8 -->|"Yes"| node9["Execute nginx start command with background flag"]
%%     click node9 openCode "<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>:60:62"
%%     node8 -->|"No"| node10["Execute nginx start command in foreground"]
%%     click node10 openCode "<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>:62:62"
%%     node9 --> node11["Return execution result"]
%%     node10 --> node11
%%     click node11 openCode "<SwmPath>[lapis/cmd/nginx.lua](lapis/cmd/nginx.lua)</SwmPath>:62:63"
%%     
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/lapis/cmd/nginx.lua" line="24">

---

In <SwmToken path="lapis/cmd/nginx.lua" pos="41:1:1" line-data="    start_nginx = function(self, background)">`start_nginx`</SwmToken> we find the nginx binary, prepare log files, and build the command to start nginx. Then we hand off to the actions module to parse and execute commands that manage the server.

```lua
      if type(environment) == "string" then
```

---

</SwmSnippet>

<SwmSnippet path="/lapis/cmd/actions.lua" line="35">

---

<SwmToken path="lapis/cmd/actions.lua" pos="35:1:1" line-data="    execute = function(self, args)">`execute`</SwmToken> filters the input args to keep only positional ones, then splits flags from plain arguments. It looks up the requested action, checks if it's valid in the current context, and runs it with the flags and arguments. If the action is unknown, it prints an error and runs the help command instead.

```lua
    execute = function(self, args)
      do
        local _tbl_0 = { }
        for i, a in pairs(args) do
          if type(i) == "number" and i > 0 then
            _tbl_0[i] = a
          end
        end
        args = _tbl_0
      end
      local flags, plain_args = parse_flags(args)
      local action_name = plain_args[1] or self.defalt_action
      local action = self:get_action(action_name)
      local rest
      do
        local _accum_0 = { }
        local _len_0 = 1
        for _index_0 = 2, #plain_args do
          local arg = plain_args[_index_0]
          _accum_0[_len_0] = arg
          _len_0 = _len_0 + 1
        end
        rest = _accum_0
      end
      if not (action) then
        print(self:format_error("unknown command `" .. tostring(action_name) .. "'"))
        self:get_action("help")[1](self, unpack(rest))
        return 
      end
      local fn = assert(action[1], "action `" .. tostring(action_name) .. "' not implemented")
      assert(self:check_context(action.context))
      return fn(self, flags, unpack(rest))
    end,
    execute_safe = function(self, args)
      local trace = false
      for _index_0 = 1, #args do
        local v = args[_index_0]
        if v == "--trace" then
          trace = true
        end
      end
      if trace then
        return self:execute(args)
      end
      return xpcall(function()
        return self:execute(args)
      end, function(err)
        err = err:match("^.-:.-:.(.*)$") or err
        local msg = colors("%{bright red}Error:%{reset} " .. tostring(err))
        print(msg)
        print(" * Run with --trace to see traceback")
        print(" * Report issues to https://github.com/leafo/lapis/issues")
        return os.exit(1)
      end)
    end,
    get_server_type = function(self)
      local config = require("lapis.config").get()
      return config.server
    end,
    get_server_module = function(self)
      return require("lapis.cmd." .. tostring(self:get_server_type()))
    end,
    get_server_actions = function(self)
      return require("lapis.cmd." .. tostring(self:get_server_type()) .. ".actions")
    end,
    check_context = function(self, contexts)
      if not (contexts) then
        return true
      end
      local s = self:get_server_module()
      for _index_0 = 1, #contexts do
        local c = contexts[_index_0]
        if c == s.type then
          return true
        end
      end
      return nil, "command not available for selected server (using " .. tostring(s.type) .. ", needs " .. tostring(table.concat(contexts, ", ")) .. ")"
    end,
    get_action = function(self, name)
      for k, v in ipairs(self.actions) do
        if v.name == name then
          return v
        end
      end
      local action
      pcall(function()
        action = require("lapis.cmd.actions." .. tostring(name))
      end)
      return action
    end,
    actions = {
      {
        name = "new",
        help = "create a new lapis project in the current directory",
        function(self, flags)
          local server_actions
          if flags.cqueues then
            server_actions = require("lapis.cmd.cqueues.actions")
          else
            server_actions = require("lapis.cmd.nginx.actions")
          end
          server_actions.new(self, flags)
          if flags.lua then
            self:write_file_safe("app.lua", require("lapis.cmd.templates.app_lua"))
            self:write_file_safe("models.lua", require("lapis.cmd.templates.models_lua"))
          else
            self:write_file_safe("app.moon", require("lapis.cmd.templates.app"))
            self:write_file_safe("models.moon", require("lapis.cmd.templates.models"))
          end
          if flags.git then
            self:write_file_safe(".gitignore", require("lapis.cmd.templates.gitignore")(flags))
          end
          if flags.tup then
            local tup_files = require("lapis.cmd.templates.tup")
            for fname, content in pairs(tup_files) do
              self:write_file_safe(fname, content)
            end
          end
        end
      },
      {
        name = "server",
        usage = "server [environment]",
        help = "build config and start server",
        function(self, flags, environment)
          if environment == nil then
            environment = default_environment()
          end
          return self:get_server_actions().server(self, flags, environment)
        end
      },
      {
        name = "build",
        usage = "build [environment]",
        help = "build config, send HUP if server running",
        context = {
          "nginx"
        },
        function(self, flags, environment)
          if environment == nil then
            environment = default_environment()
          end
          local write_config_for
          write_config_for = require("lapis.cmd.nginx").write_config_for
          write_config_for(environment)
          local send_hup
          send_hup = require("lapis.cmd.nginx").send_hup
          local pid = send_hup()
          if pid then
            return print(colors("%{green}HUP " .. tostring(pid)))
          end
        end
      },
      {
        name = "hup",
        hidden = true,
        help = "send HUP signal to running server",
        context = {
          "nginx"
        },
        function(self)
          local send_hup
          send_hup = require("lapis.cmd.nginx").send_hup
          local pid = send_hup()
          if pid then
            return print(colors("%{green}HUP " .. tostring(pid)))
          else
            return self:fail_with_message("failed to find nginx process")
          end
        end
      },
      {
        name = "term",
        help = "sends TERM signal to shut down a running server",
        context = {
          "nginx"
        },
        function(self)
          local send_term
          send_term = require("lapis.cmd.nginx").send_term
          local pid = send_term()
          if pid then
            return print(colors("%{green}TERM " .. tostring(pid)))
          else
            return self:fail_with_message("failed to find nginx process")
          end
        end
      },
      {
        name = "signal",
        hidden = true,
        help = "send arbitrary signal to running server",
        context = {
          "nginx"
        },
        function(self, flags, signal)
          assert(signal, "Missing signal")
          local send_signal
          send_signal = require("lapis.cmd.nginx").send_signal
          local pid = send_signal(signal)
          if pid then
            return print(colors("%{green}Sent " .. tostring(signal) .. " to " .. tostring(pid)))
          else
            return self:fail_with_message("failed to find nginx process")
          end
        end
      },
      {
        name = "exec",
        usage = "exec <lua-string>",
        help = "execute Lua on the server",
        context = {
          "nginx"
        },
        function(self, flags, code, environment)
          if environment == nil then
            environment = default_environment()
          end
          if not (code) then
            self:fail_with_message("missing lua-string: exec <lua-string>")
          end
          local attach_server, get_pid
          do
            local _obj_0 = require("lapis.cmd.nginx")
            attach_server, get_pid = _obj_0.attach_server, _obj_0.get_pid
          end
          if not (get_pid()) then
            print(colors("%{green}Using temporary server..."))
          end
          local server = attach_server(environment)
          print(server:exec(code))
          return server:detach()
        end
      },
      {
        name = "migrate",
        usage = "migrate [environment]",
        help = "run migrations",
        function(self, flags, environment)
          if environment == nil then
            environment = default_environment()
          end
          local env = require("lapis.environment")
          env.push(environment, {
            show_queries = true
          })
          local migrations = require("lapis.db.migrations")
          migrations.run_migrations(require("migrations"))
          return env.pop()
        end
      },
      {
        name = "generate",
        usage = "generate <template> [args...]",
        help = "generates a new file from template",
        function(self, flags, template_name, ...)
          local tpl, module_name
          pcall(function()
            module_name = "generators." .. tostring(template_name)
            tpl = require(module_name)
          end)
          if not (tpl) then
            tpl = require("lapis.cmd.templates." .. tostring(template_name))
          end
          if not (type(tpl) == "table") then
            error("invalid generator `" .. tostring(module_name or template_name) .. "`, module must be table")
          end
          local writer = {
            write = function(_, ...)
              return assert(self:write_file_safe(...))
            end,
            mod_to_path = function(self, mod)
              return mod:gsub("%.", "/")
            end
          }
          if tpl.check_args then
            tpl.check_args(...)
          end
          if not (type(tpl.write) == "function") then
            error("generator `" .. tostring(module_name or template_name) .. "` is missing write function")
          end
          return tpl.write(writer, ...)
        end
      },
      {
        name = "help",
        help = "show this text",
        function(self)
          print(colors("Lapis " .. tostring(require("lapis.version"))))
          print("usage: lapis <action> [arguments]")
          local find_nginx
          find_nginx = require("lapis.cmd.nginx").find_nginx
          local nginx = find_nginx()
          if nginx then
            print("using nginx: " .. tostring(nginx))
          else
            print("can not find suitable server installation")
          end
          print("default environment: " .. tostring(default_environment()))
          print()
          print("Available actions:")
          print()
          print(columnize((function()
            local _accum_0 = { }
            local _len_0 = 1
            local _list_0 = self.actions
            for _index_0 = 1, #_list_0 do
              local t = _list_0[_index_0]
              if not t.hidden then
                _accum_0[_len_0] = {
                  t.usage or t.name,
                  t.help
                }
                _len_0 = _len_0 + 1
              end
            end
            return _accum_0
          end)()))
          return print()
        end
      }
    }
  }
```

---

</SwmSnippet>

<SwmSnippet path="/lapis/cmd/nginx.lua" line="100">

---

<SwmToken path="lapis/cmd/nginx.lua" pos="100:1:1" line-data="    find_nginx = function(self)">`find_nginx`</SwmToken> looks for an OpenResty nginx binary by first checking an environment variable, then searching predefined paths. It verifies binaries by running them with '-v' and matching the output against OpenResty version strings. The first valid binary found is cached and returned.

```lua
    find_nginx = function(self)
      if self._nginx_path then
        return self._nginx_path
      end
      do
        local to_check = os.getenv("LAPIS_OPENRESTY")
        if to_check then
          if self:check_binary_is_openresty(to_check) then
            self._nginx_path = to_check
            return self._nginx_path
          end
        end
      end
      local _list_0 = self.nginx_search_paths
      for _index_0 = 1, #_list_0 do
        local prefix = _list_0[_index_0]
        local to_check = tostring(prefix) .. tostring(self.nginx_bin)
        if self:check_binary_is_openresty(to_check) then
          self._nginx_path = to_check
          return self._nginx_path
        end
      end
    end,
    check_binary_is_openresty = function(self, path)
      local cmd = tostring(path) .. " -v 2>&1"
      local handle = io.popen(cmd)
      local out = handle:read()
      handle:close()
      local matched = out:match("^nginx version: ngx_openresty/") or out:match("^nginx version: openresty/")
      if matched then
        return path
      end
    end,
    attach_server = function(self, environment, env_overrides)
      assert(not self.current_server, "a server is already attached (did you forget to detach?)")
      local server = self:AttachedServer()
      server:start(environment, env_overrides)
      self.current_server = server
      return server
    end,
    detach_server = function(self)
      if not (self.current_server) then
        error("no server is attached")
      end
      self.current_server:detach()
      self.current_server = nil
      return true
    end,
    write_config_for = function(self, environment, process_fn, ...)
      if type(environment) == "string" then
        local config = require("lapis.config")
        environment = config.get(environment)
      end
      local compiler = self.ConfigCompiler()
      local compiled
      if path.exists(self.config_path_etlua) then
        compiled = compiler:compile_etlua_config(path.read_file(self.config_path_etlua), environment)
      else
        compiled = compiler:compile_config(path.read_file(self.config_path), environment)
      end
      if process_fn then
        compiled = process_fn(compiled, ...)
      end
      return path.write_file(self.compiled_config_path, compiled)
    end
  }
```

---

</SwmSnippet>

<SwmSnippet path="/lapis/cmd/nginx.lua" line="23">

---

<SwmToken path="lapis/cmd/nginx.lua" pos="23:1:1" line-data="    exec = function(self, cmd)">`exec`</SwmToken> runs shell commands. In <SwmToken path="lapis/cmd/nginx.lua" pos="41:1:1" line-data="    start_nginx = function(self, background)">`start_nginx`</SwmToken>, it is used to touch log files and execute the nginx start command with the constructed root path. The function also handles path escaping and background execution of nginx.

```lua
    exec = function(self, cmd)
      return os.execute(cmd)
    end,
    set_base_path = function(self, p)
      if p == nil then
        p = ""
      end
      self.base_path = p
      local _list_0 = {
        "config_path",
        "config_path_etlua",
        "compiled_config_path"
      }
      for _index_0 = 1, #_list_0 do
        local k = _list_0[_index_0]
        self[k] = path.join(self.base_path, self.__class.__base[k])
      end
    end,
    start_nginx = function(self, background)
      if background == nil then
        background = false
      end
      local nginx = self:find_nginx()
      if not (nginx) then
        return nil, "can't find nginx"
      end
      path.mkdir(path.join(self.base_path, "logs"))
      self:exec("touch '" .. tostring(shell_escape(path.join(self.base_path, "logs/error.log"))) .. "'")
      self:exec("touch '" .. tostring(shell_escape(path.join(self.base_path, "logs/access.log"))) .. "'")
      local root
      if self.base_path:match("^/") then
        root = "'" .. tostring(shell_escape(self.base_path)) .. "'"
      else
        root = '"$(pwd)"/' .. "'" .. tostring(shell_escape(self.base_path)) .. "'"
      end
      local cmd = nginx .. " -p " .. tostring(root) .. " -c '" .. tostring(shell_escape(path.filename(self.compiled_config_path))) .. "'"
      if background then
        cmd = cmd .. " > /dev/null 2>&1 &"
      end
      return self:exec(cmd)
    end,
    get_pid = function(self)
      local pidfile = io.open(path.join(self.base_path, "logs/nginx.pid"))
      if not (pidfile) then
        return 
      end
      local pid = pidfile:read("*a")
      pidfile:close()
      return pid:match("[^%s]+")
    end,
    send_signal = function(self, signal)
      do
        local pid = self:get_pid()
        if pid then
          self:exec("kill -s " .. tostring(signal) .. " " .. tostring(pid))
          return pid
        end
      end
    end,
    send_hup = function(self)
      do
        local pid = self:get_pid()
        if pid then
          self:exec("kill -HUP " .. tostring(pid))
          return pid
        end
      end
    end,
    send_term = function(self)
      do
        local pid = self:get_pid()
        if pid then
          self:exec("kill " .. tostring(pid))
          return pid
        end
      end
    end,
    find_nginx = function(self)
      if self._nginx_path then
        return self._nginx_path
      end
      do
        local to_check = os.getenv("LAPIS_OPENRESTY")
        if to_check then
          if self:check_binary_is_openresty(to_check) then
            self._nginx_path = to_check
            return self._nginx_path
          end
        end
      end
      local _list_0 = self.nginx_search_paths
      for _index_0 = 1, #_list_0 do
        local prefix = _list_0[_index_0]
        local to_check = tostring(prefix) .. tostring(self.nginx_bin)
        if self:check_binary_is_openresty(to_check) then
          self._nginx_path = to_check
          return self._nginx_path
        end
      end
    end,
    check_binary_is_openresty = function(self, path)
      local cmd = tostring(path) .. " -v 2>&1"
      local handle = io.popen(cmd)
      local out = handle:read()
      handle:close()
      local matched = out:match("^nginx version: ngx_openresty/") or out:match("^nginx version: openresty/")
      if matched then
        return path
      end
    end,
    attach_server = function(self, environment, env_overrides)
      assert(not self.current_server, "a server is already attached (did you forget to detach?)")
      local server = self:AttachedServer()
      server:start(environment, env_overrides)
      self.current_server = server
      return server
    end,
    detach_server = function(self)
      if not (self.current_server) then
        error("no server is attached")
      end
      self.current_server:detach()
      self.current_server = nil
      return true
    end,
    write_config_for = function(self, environment, process_fn, ...)
      if type(environment) == "string" then
        local config = require("lapis.config")
        environment = config.get(environment)
      end
      local compiler = self.ConfigCompiler()
      local compiled
      if path.exists(self.config_path_etlua) then
        compiled = compiler:compile_etlua_config(path.read_file(self.config_path_etlua), environment)
      else
        compiled = compiler:compile_config(path.read_file(self.config_path), environment)
      end
      if process_fn then
        compiled = process_fn(compiled, ...)
      end
      return path.write_file(self.compiled_config_path, compiled)
    end
  }
```

---

</SwmSnippet>

<SwmSnippet path="/lapis/cmd/nginx.lua" line="25">

---

After <SwmToken path="lapis/cmd/nginx.lua" pos="23:1:1" line-data="    exec = function(self, cmd)">`exec`</SwmToken> returns in <SwmToken path="lapis/cmd/nginx.lua" pos="41:1:1" line-data="    start_nginx = function(self, background)">`start_nginx`</SwmToken>, the function compiles the config for the given environment, optionally processes it, and writes it to the compiled config path. This keeps the config ready for nginx.

```lua
        local config = require("lapis.config")
        environment = config.get(environment)
      end
      local compiler = self.ConfigCompiler()
      local compiled
      if path.exists(self.config_path_etlua) then
        compiled = compiler:compile_etlua_config(path.read_file(self.config_path_etlua), environment)
      else
        compiled = compiler:compile_config(path.read_file(self.config_path), environment)
      end
      if process_fn then
        compiled = process_fn(compiled, ...)
      end
      return path.write_file(self.compiled_config_path, compiled)
    end
  }
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBTHVhbGFwaXMlM0ElM0FHb3BpbmF0aHJlZGR5NjY=" repo-name="Lualapis"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
