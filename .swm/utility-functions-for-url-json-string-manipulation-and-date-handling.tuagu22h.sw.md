---
title: 'Utility Functions for URL, JSON, String Manipulation, and Date Handling'
---
# introduction

This document explains key utility functions implemented in <SwmPath>[lapis/util.lua](lapis/util.lua)</SwmPath>. These functions handle URL parsing and encoding, JSON serialization, string manipulation, and date calculations.

We will cover:

1. How query strings are parsed and encoded.
2. The approach to JSON encoding with userdata support.
3. String transformations like slugify, underscore, and camelize.
4. Date difference calculation and human-readable time formatting.
5. The autoload mechanism for lazy module loading.

# query string parsing and encoding

Parsing query strings uses LPeg patterns to split key-value pairs and unescape them. The <SwmToken path="lapis/util.lua" pos="35:0:0" line-data="inject_tuples = function(tbl)">`inject_tuples`</SwmToken> function then converts the list of tuples into a table with keys mapped to values or true if no value is present. This design allows flexible handling of query parameters, including those without explicit values.

Encoding reverses this process by iterating over a table and building a query string. It supports boolean values (true means key only, false skips the pair) and handles numeric keys with table values as tuples. The function uses <SwmToken path="lapis/util.lua" pos="66:11:13" line-data="  local _escape = ngx and ngx.escape_uri or escape">`ngx.escape_uri`</SwmToken> if available for escaping, falling back to socket.url.escape otherwise.

<SwmSnippet path="/lapis/util.lua" line="34">

---

This approach ensures robust and consistent query string handling for URL manipulation.

```lua
end
inject_tuples = function(tbl)
  for _index_0 = 1, #tbl do
    local tuple = tbl[_index_0]
    tbl[tuple[1]] = tuple[2] or true
  end
end
do
  local C, P, S, Ct
  do
    local _obj_0 = require("lpeg")
    C, P, S, Ct = _obj_0.C, _obj_0.P, _obj_0.S, _obj_0.Ct
  end
  local char = (P(1) - S("=&"))
  local chunk = C(char ^ 1)
  local chunk_0 = C(char ^ 0)
  local tuple = Ct(chunk / unescape * "=" * (chunk_0 / unescape) + chunk)
  local query = S("?#") ^ -1 * Ct(tuple * (P("&") * tuple) ^ 0)
  parse_query_string = function(str)
    do
      local out = query:match(str)
      if out then
        inject_tuples(out)
      end
      return out
    end
  end
end
encode_query_string = function(t, sep)
  if sep == nil then
    sep = "&"
  end
  local _escape = ngx and ngx.escape_uri or escape
  local i = 0
  local buf = { }
  for k, v in pairs(t) do
    local _continue_0 = false
    repeat
      if type(k) == "number" and type(v) == "table" then
        k, v = v[1], v[2]
        if v == nil then
          v = true
        end
      end
      if v == false then
        _continue_0 = true
        break
      end
      buf[i + 1] = _escape(k)
      if v == true then
        buf[i + 2] = sep
        i = i + 2
      else
        buf[i + 2] = "="
        buf[i + 3] = _escape(v)
        buf[i + 4] = sep
        i = i + 4
      end
      _continue_0 = true
    until true
    if not _continue_0 then
      break
    end
  end
  buf[i] = nil
  return concat(buf)
```

---

</SwmSnippet>

# json encoding with userdata support

The <SwmToken path="lapis/util.lua" pos="257:8:8" line-data="          _tbl_0[k] = json_encodable(v)">`json_encodable`</SwmToken> function recursively converts tables into JSON-serializable structures. It tracks seen tables to avoid cycles. It also supports encoding certain userdata types recognized by the cjson library, like <SwmToken path="lapis/util.lua" pos="241:2:4" line-data="  [json.null] = true">`json.null`</SwmToken> and <SwmToken path="lapis/util.lua" pos="243:2:4" line-data="if json.empty_array then">`json.empty_array`</SwmToken>, by including them directly.

Functions and threads are excluded from encoding by returning nil. This selective encoding ensures that only valid JSON data is produced, preventing runtime errors during serialization.

<SwmSnippet path="/lapis/util.lua" line="250">

---

The <SwmToken path="lapis/util.lua" pos="270:0:0" line-data="to_json = function(obj)">`to_json`</SwmToken> and <SwmToken path="lapis/util.lua" pos="273:0:0" line-data="from_json = function(obj)">`from_json`</SwmToken> functions wrap cjson.encode and decode, using <SwmToken path="lapis/util.lua" pos="257:8:8" line-data="          _tbl_0[k] = json_encodable(v)">`json_encodable`</SwmToken> to prepare objects for encoding.

```lua
  local _exp_0 = type(obj)
  if "table" == _exp_0 then
    if not (seen[obj]) then
      seen[obj] = true
      local _tbl_0 = { }
      for k, v in pairs(obj) do
        if type(k) == "string" or type(k) == "number" then
          _tbl_0[k] = json_encodable(v)
        end
      end
      return _tbl_0
    end
  elseif "userdata" == _exp_0 then
    return encodable_userdata[obj] and obj
  elseif "function" == _exp_0 or "thread" == _exp_0 then
    return nil
  else
    return obj
  end
end
to_json = function(obj)
  return json.encode(json_encodable(obj))
end
from_json = function(obj)
  return json.decode(obj)
end
build_url = function(parts)
  local out = parts.path or ""
  if parts.query then
    out = out .. ("?" .. parts.query)
  end
  if parts.fragment then
    out = out .. ("#" .. parts.fragment)
  end
  do
    local host = parts.host
    if host then
      host = "//" .. host
      if parts.port then
        host = host .. (":" .. parts.port)
      end
      if parts.scheme then
        if parts.scheme ~= "" then
          host = parts.scheme .. ":" .. host
        end
      end
      if parts.path and out:sub(1, 1) ~= "/" then
        out = "/" .. out
      end
```

---

</SwmSnippet>

# string transformations

Several string utilities convert between common naming conventions:

- slugify replaces spaces and underscores with dashes, removes non-alphanumeric characters except dashes, and lowercases the result. This is useful for URL-friendly strings.
- underscore extracts lowercase words from a string and joins them with underscores, converting camelCase or spaced words into snake_case.
- camelize splits a string by underscores and capitalizes each part, joining them without separators to produce CamelCase.

<SwmSnippet path="/lapis/util.lua" line="130">

---

These functions simplify consistent naming transformations needed in web applications.

```lua
  return _tbl_0
end
slugify = function(str)
  return (str:gsub("[%s_]+", "-"):gsub("[^%w%-]+", ""):gsub("-+", "-")):lower()
end
underscore = function(str)
  local words
  do
    local _accum_0 = { }
    local _len_0 = 1
    for word in str:gmatch("%L*%l+") do
      _accum_0[_len_0] = word:lower()
      _len_0 = _len_0 + 1
    end
    words = _accum_0
  end
  return concat(words, "_")
end
do
  local patt = "[^" .. tostring(escape_pattern("_")) .. "]+"
  camelize = function(str)
    return concat((function()
      local _accum_0 = { }
      local _len_0 = 1
      for part in str:gmatch(patt) do
        _accum_0[_len_0] = part:sub(1, 1):upper() .. part:sub(2)
        _len_0 = _len_0 + 1
      end
      return _accum_0
    end)())
  end
end
uniquify = function(list)
  local seen = { }
```

---

</SwmSnippet>

# date difference and human-readable time

<SwmToken path="lapis/util.lua" pos="304:0:0" line-data="date_diff = function(later, sooner)">`date_diff`</SwmToken> calculates the difference between two dates using the date library. It breaks down the difference into years, days, hours, minutes, and seconds, adjusting the remainder after each unit is extracted. The result is a table listing each time unit and its count.

<SwmToken path="lapis/util.lua" pos="358:0:0" line-data="time_ago = function(time)">`time_ago`</SwmToken> returns the difference between the current time and a given timestamp.

<SwmToken path="lapis/util.lua" pos="369:1:1" line-data="  time_ago_in_words = function(time, parts, suffix)">`time_ago_in_words`</SwmToken> formats this difference into a human-readable string like "2 days, 3 hours ago". It supports limiting the number of parts and customizing the suffix.

<SwmSnippet path="/lapis/util.lua" line="302">

---

This layered approach separates raw calculation from presentation, making it easy to reuse or extend.

```lua
  return out
end
date_diff = function(later, sooner)
  if later < sooner then
    sooner, later = later, sooner
  end
  local diff = date.diff(later, sooner)
  local times = { }
  local days = floor(diff:spandays())
  if days >= 365 then
    local years = floor(diff:spandays() / 365)
    times.years = years
    insert(times, {
      "years",
      years
    })
    diff:addyears(-years)
    days = days - (years * 365)
  end
  if days >= 1 then
    times.days = days
    insert(times, {
      "days",
      days
    })
    diff:adddays(-days)
  end
  local hours = floor(diff:spanhours())
  if hours >= 1 then
    times.hours = hours
    insert(times, {
      "hours",
      hours
    })
    diff:addhours(-hours)
  end
  local minutes = floor(diff:spanminutes())
  if minutes >= 1 then
    times.minutes = minutes
    insert(times, {
      "minutes",
      minutes
    })
    diff:addminutes(-minutes)
  end
  local seconds = floor(diff:spanseconds())
  if seconds >= 1 or not next(times) then
    times.seconds = seconds
    insert(times, {
      "seconds",
      seconds
    })
    diff:addseconds(-seconds)
  end
  return times, true
end
time_ago = function(time)
  return date_diff(date(true), date(time))
end
do
  local singular = {
    years = "year",
    days = "day",
    hours = "hour",
    minutes = "minute",
    seconds = "second"
  }
  time_ago_in_words = function(time, parts, suffix)
    if parts == nil then
      parts = 1
    end
    if suffix == nil then
      suffix = "ago"
    end
    local ago = type(time) == "table" and time or time_ago(time)
    local out = ""
    local i = 1
    while parts > 0 do
      parts = parts - 1
      local segment = ago[i]
      i = i + 1
      if not (segment) then
        break
      end
      local val = segment[2]
      local word = val == 1 and singular[segment[1]] or segment[1]
      if #out > 0 then
        out = out .. ", "
      end
      out = out .. (val .. " " .. word)
    end
    if suffix and suffix ~= "" then
      return out .. " " .. suffix
    else
      return out
    end
```

---

</SwmSnippet>

# autoload for lazy module loading

The autoload function creates a table with a metatable that intercepts missing keys. When a module name is accessed, it tries to require it from a list of prefixes, trying both the original and underscored module names.

If found, the module is cached in the table for future access. This defers module loading until actually needed, reducing startup time and memory usage.

<SwmSnippet path="/lapis/util.lua" line="404">

---

It also handles errors gracefully, only raising them if the failure is not due to the module being absent.

```lua
end
do
  local try_require
  try_require = function(mod_name)
    local mod
    local success, err = pcall(function()
      mod = require(mod_name)
    end)
    if not success and not err:match("module '" .. tostring(mod_name) .. "' not found:") then
      error(err)
    end
    return mod
  end
  autoload = function(...)
    local prefixes = {
      ...
    }
    local last = prefixes[#prefixes]
    local t
    if type(last) == "table" then
      prefixes[#prefixes] = nil
      t = last
    else
      t = { }
    end
    assert(next(prefixes), "missing prefixes for autoload")
    return setmetatable(t, {
      __index = function(self, mod_name)
        local mod
        for _index_0 = 1, #prefixes do
          local prefix = prefixes[_index_0]
          mod = try_require(prefix .. "." .. mod_name)
          if not (mod) then
            mod = try_require(prefix .. "." .. underscore(mod_name))
          end
          if mod then
            break
          end
        end
        self[mod_name] = mod
        return mod
      end
    })
  end
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBTHVhbGFwaXMlM0ElM0FHb3BpbmF0aHJlZGR5NjY=" repo-name="Lualapis"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
