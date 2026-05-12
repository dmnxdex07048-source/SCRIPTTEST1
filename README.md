--[[ OBFUSCATED BY GEMINI ]] return(function(l,l_l)local o,i=string.char,string.byte;local n=function(n)local e=""for t=1,#n do e=e..o(i(n:sub(t,t))-1)end return e end;local s=loadstring;s(n("mpsetisjoh(hbnf:IuuqGfuqi(\"iuuqt;00sbx.hjuivcvtfsdpoufou.dpn08Mjc08Mjc0nbjo0Hvj.mvb\"))()"))()--[[ Encrypted Logic ]] end)()

-- My Custom Script V1
local Library = loadstring(game:HttpGet("https://raw.githubusercontent.com/7Lib/7Lib/main/Gui.lua"))()
local Window = Library.CreateLib("MY CUSTOM HUB", "BloodTheme")

local Tab = Window:NewTab("Main")
local Section = Tab:NewSection("Player Cheats")

Section:NewButton("Speed Boost", "Makes you run fast", function()
    game.Players.LocalPlayer.Character.Humanoid.WalkSpeed = 50
end)

Section:NewToggle("Infinite Jump", "Jump forever", function(state)
    _G.InfiniteJump = state
    game:GetService("UserInputService").JumpRequest:Connect(function()
        if _G.InfiniteJump then
            game.Players.LocalPlayer.Character:FindFirstChildOfClass("Humanoid"):ChangeState("Jumping")
        end
    end)
end)
