# Admin-panel-hanz
-- ===== ADMIN SYSTEM ONE FILE =====
-- Upload ieu ka GitHub terus pake RAW URL na di ServerLoader

return {
    Config = {
        Admins = {
            ["YourUsernameHere"] = true, -- GANTI kana username anjeun
        },
        Banned = {},
        Theme = {
            Background = {25,25,25},
            ButtonColor = {0,170,255},
            TextColor = {255,255,255},
        },
    },

    Commands = [[
local Commands = {}
local Players = game:GetService("Players")

local function findPlayer(part)
    part = string.lower(part or "")
    for _,p in pairs(Players:GetPlayers()) do
        if string.find(string.lower(p.Name), part, 1, true) then
            return p
        end
    end
end

function Commands.kick(admin, targetName)
    local t = findPlayer(targetName)
    if t then t:Kick("Kicked by "..admin.Name) end
end

function Commands.ban(admin, targetName, config)
    local t = findPlayer(targetName)
    if t then
        config.Banned[tostring(t.UserId)] = true
        t:Kick("Banned by "..admin.Name)
    end
end

function Commands.speed(admin, target, value)
    local t = findPlayer(target) or admin
    if t.Character and t.Character:FindFirstChildOfClass("Humanoid") then
        t.Character:FindFirstChildOfClass("Humanoid").WalkSpeed = tonumber(value) or 16
    end
end

function Commands.fly(admin, target)
    local t = findPlayer(target) or admin
    local hum = t.Character and t.Character:FindFirstChildOfClass("Humanoid")
    if hum then hum.PlatformStand = true end
end

function Commands.unfly(admin, target)
    local t = findPlayer(target) or admin
    local hum = t.Character and t.Character:FindFirstChildOfClass("Humanoid")
    if hum then hum.PlatformStand = false end
end

function Commands.tp(admin, target)
    local t = findPlayer(target)
    if t and admin.Character and t.Character then
        admin.Character:SetPrimaryPartCFrame(t.Character.PrimaryPart.CFrame)
    end
end

function Commands.bring(admin, target)
    local t = findPlayer(target)
    if t and admin.Character and t.Character then
        t.Character:SetPrimaryPartCFrame(admin.Character.PrimaryPart.CFrame)
    end
end

function Commands.shutdown(admin)
    for _,p in pairs(Players:GetPlayers()) do
        p:Kick("Shutdown by "..admin.Name)
    end
end

return Commands
    ]],

    Client = [[
local plr = game.Players.LocalPlayer
local Rep = game.ReplicatedStorage
local ev = Rep:WaitForChild("Admin_Events")
local n = ev:WaitForChild("NotifyServer")

local gui = Instance.new("ScreenGui", plr.PlayerGui)
gui.Name = "AdminGui"
gui.ResetOnSpawn = false

local fr = Instance.new("Frame", gui)
fr.Size = UDim2.new(0,200,0,280)
fr.Position = UDim2.new(0,10,0.5,-140)
fr.BackgroundColor3 = Color3.fromRGB(25,25,25)

local lay = Instance.new("UIListLayout", fr)
lay.Padding = UDim.new(0,6)

local function btn(txt,cmd)
    local b = Instance.new("TextButton", fr)
    b.Size = UDim2.new(1,-10,0,28)
    b.Text = txt
    b.BackgroundColor3 = Color3.fromRGB(0,170,255)
    b.TextColor3 = Color3.fromRGB(255,255,255)
    b.MouseButton1Click:Connect(function()
        n:FireServer(cmd)
    end)
end

btn("Kick", "/kick")
btn("Ban", "/ban")
btn("Speed 50", "/speed 50")
btn("Fly", "/fly")
btn("Unfly", "/unfly")
btn("TP", "/tp")
btn("Bring", "/bring")
btn("Shutdown", "/shutdown")

plr.Chatted:Connect(function(m)
    if string.sub(m,1,1)=="/" then
        n:FireServer(m)
    end
end)
    ]]
}
