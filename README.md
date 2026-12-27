
-- FREE PUNCH HUB | DELTA EDITION
-- Visual-only UI
-- Half Punch

local Players = game:GetService("Players")
local CoreGui = game:GetService("CoreGui")
local RunService = game:GetService("RunService")

local old = CoreGui:FindFirstChild("FreePunchHub")
if old then old:Destroy() end

local gui = Instance.new("ScreenGui")
gui.Name = "FreePunchHub"
gui.ResetOnSpawn = false
gui.Parent = CoreGui

local function create(class, props, parent)
    local obj = Instance.new(class)
    for k,v in pairs(props) do
        obj[k] = v
    end
    obj.Parent = parent
    return obj
end

local function round(obj)
    create("UICorner", {
        CornerRadius = UDim.new(0,10)
    }, obj)
end

local function window(title, position, size)
    local f = create("Frame", {
        Size = size,
        Position = position,
        BackgroundColor3 = Color3.fromRGB(20,20,35),
        BorderSizePixel = 0
    }, gui)
    round(f)

    create("UIStroke", {
        Color = Color3.fromRGB(170,70,255),
        Thickness = 2
    }, f)

    local header = create("TextLabel", {
        Size = UDim2.new(1,0,0,38),
        BackgroundColor3 = Color3.fromRGB(43,25,68),
        Text = title,
        TextColor3 = Color3.new(1,1,1),
        Font = Enum.Font.GothamBold,
        TextSize = 15
    }, f)
    round(header)

    create("UIDragDetector", {}, f)

    return f
end

local function button(parent, text, y, callback)
    local b = create("TextButton", {
        Size = UDim2.new(1,-20,0,36),
        Position = UDim2.fromOffset(10,y),
        BackgroundColor3 = Color3.fromRGB(55,38,85),
        Text = text,
        TextColor3 = Color3.new(1,1,1),
        Font = Enum.Font.GothamBold,
        TextSize = 13,
        AutoButtonColor = true
    }, parent)
    round(b)
    b.MouseButton1Click:Connect(callback)
    return b
end

-- MAIN HUB

local main = window(
    "✦ FREE PUNCH HUB ✦",
    UDim2.new(0.08,0,0.25,0),
    UDim2.fromOffset(250,280)
)

-- DROP KICK WINDOW

local kick = window(
    "⚡ DROP KICK MENU",
    UDim2.new(0.52,0,0.25,0),
    UDim2.fromOffset(230,170)
)
kick.Visible = false

button(main,"⚡ DROP KICK",50,function()
    kick.Visible = not kick.Visible
end)

button(main,"🌈 RAINBOW STAR",92,function()
    local star = create("TextLabel", {
        Size = UDim2.fromOffset(65,65),
        Position = UDim2.new(0.5,-32,0.65,0),
        BackgroundTransparency = 1,
        Text = "✦",
        TextSize = 55
    },gui)

    task.spawn(function()
        while star.Parent do
            star.TextColor3 =
                Color3.fromHSV((tick()%5)/5,1,1)
            RunService.RenderStepped:Wait()
        end
    end)
end)

button(main,"👁 ESP VISUAL DEMO",134,function()
    local status = main:FindFirstChild("ESPStatus")
    if status then
        status:Destroy()
    else
        create("TextLabel", {
            Name = "ESPStatus",
            Size = UDim2.new(1,-20,0,30),
            Position = UDim2.fromOffset(10,180),
            BackgroundTransparency = 1,
            Text = "ESP VISUAL DEMO: ON",
            TextColor3 = Color3.fromRGB(80,255,140),
            TextSize = 12
        },main)
    end
end)

button(main,"MINIMIZE",176,function()
    for _,v in ipairs(main:GetChildren()) do
        if v:IsA("TextButton") or v.Name == "ESPStatus" then
            v.Visible = not v.Visible
        end
    end
end)

button(main,"CLOSE HUB",218,function()
    gui:Destroy()
end)

button(kick,"DROP KICK DEMO",50,function()
    print("Drop Kick visual demo activated")
end)

button(kick,"CLOSE MENU",95,function()
    kick.Visible = false
end)

print("FREE PUNCH HUB loaded!")
