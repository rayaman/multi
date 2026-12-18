# Multi Version: 16.3.0 -
**Key Changes**
- Fixed connection multiplying
- Optimizing the library
- Updated task management support

Refer to the [Change Log](https://github.com/rayaman/multi/wiki/Changelog) for more information

Found an issue? Please [submit it](https://github.com/rayaman/multi/issues) and someone will look into it!

My multitasking library for lua. It is a pure lua binding, with exceptions of the integrations.

</br>

Progress is being made in [v16.3.0](https://github.com/rayaman/multi/tree/v16.3.0)
---

</br>

INSTALLING
----------
Link to optional dependencies:
- [lanes](https://github.com/LuaLanes/lanes) `luarocks install lanes`

- [chronos](https://github.com/ldrumm/chronos) `luarocks install chronos`

- [love2d](https://love2d.org/)
	
   When using love2d add multi:uManager() or any processor to love.update()

   ```lua
   function love.update(dt)
		multi:uManager()
   end
   ```

To install copy the multi folder into your environment and you are good to go</br>
If you want to use the system threads, then you'll need to install lanes or love2d game engine!

```
luarocks install multi
```

Discord
-------
Have a question or need realtime assistance? Feel free to join the discord!</br>
https://discord.gg/U8UspuA

Planned features/TODO
---------------------
- [x] ~~Create test suite (In progress, mostly done)~~
- [ ] Network Parallelism rework

Usage: [Check out the wiki for the full documentation](https://github.com/rayaman/multi/wiki)
-----

The wiki is the canonical documentation: [Getting Started](https://github.com/rayaman/multi/wiki/Getting-Started) ·
[Core Concepts](https://github.com/rayaman/multi/wiki/Core-Concepts) ·
[Actors](https://github.com/rayaman/multi/wiki/Actors) ·
[Connections](https://github.com/rayaman/multi/wiki/Connections) ·
[Threading](https://github.com/rayaman/multi/wiki/Threading) ·
[Processors and Services](https://github.com/rayaman/multi/wiki/Processors-and-Services) ·
[System Threading](https://github.com/rayaman/multi/wiki/System-Threading) ·
[Priority System](https://github.com/rayaman/multi/wiki/Priority-System) ·
[Quick Reference](https://github.com/rayaman/multi/wiki/Quick-Reference) ·
[Changelog](https://github.com/rayaman/multi/wiki/Changelog)

A copy of the reference docs also lives in [`docs/`](docs/Documentation.md).

You can run tests in 2 ways:
```
lua tests/runtests.lua (Runs all tests, attempts to use lanes)
love tests (Runs all tests in love2d env)
```

```lua
local multi, thread = require("multi"):init()
GLOBAL, THREAD = require("multi.integration.threading"):init()

multi:newSystemThread("System Thread",function()
	while true do
		THREAD.sleep(.1)
		io.write(" World")
		THREAD.kill()
	end
end)

multi:newThread("Coroutine Based Thread",function()
	while true do
		io.write("Hello")
		thread.sleep(.1)
		thread.kill()
	end
end)

multi:newTLoop(function(loop)
	print("!")
	loop:Destroy()
	os.exit()
end,.3)

multi:mainloop()

--[[
while true do
	multi:uManager()
end
]]
```

Known Bugs/Issues
-----------------
Check the [Issues tab](https://github.com/rayaman/multi/issues) for issues
