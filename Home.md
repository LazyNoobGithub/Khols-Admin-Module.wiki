Welcome to the khols admin module script documentation.
YOU WILL NEED VIP FOR THIS TO WORK!!!

Run Command:
```lua
<function> kholsmodule:runcmd({command})
```

Avatar [presets]:
```lua
<function> kholsmodule:avatar({normal,sky,grass,tix,antlers})
```

Inject:
```lua
<function> kholsmodule:inject() -- execute the "help" command and then inject. You can close after.
```

Example Script:
```lua
-- smoke tool script for khols admin
if game.Players.LocalPlayer.Backpack:FindFirstChild("Smoke") then
game.Players.LocalPlayer.Backpack:FindFirstChild("Smoke"):Destroy()
end

local activated = false
local modulescript = loadstring(game:HttpGet("https://raw.githubusercontent.com/LazyNoobGithub/Khols-Admin-Module/main/modulescript"))()
local smoketool = Instance.new("Tool",game.Players.LocalPlayer.Backpack)
smoketool.Name = "Smoke"
smoketool.RequiresHandle = false

smoketool.Equipped:Connect(function()
modulescript:runcmd("smoke me")
end)

smoketool.Activated:Connect(function()
if activated == false then
modulescript:runcmd("fire me 5")
activated = true
elseif activated == true then
modulescript:runcmd("unfire")
activated = false
end
end)

smoketool.Unequipped:Connect(function()
modulescript:runcmd("unsmoke me")
end)

modulescript:runcmd("unsmoke")
```

Keep in mind this is in beta and the first version WILL BE OBFUSTUCATED.