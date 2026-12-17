
local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

local screen = Instance.new("ScreenGui")
screen.Name = "gabriel.finn gay"
screen.ResetOnSpawn = false
screen.Parent = playerGui

local frame = Instance.new("Frame")
frame.Name = "MainFrame"
frame.Size = UDim2.new(0, 210, 0, 115)
frame.Position = UDim2.new(0.5, -105, 0.5, -57)
frame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
frame.BorderSizePixel = 0
frame.Parent = screen

Instance.new("UICorner", frame).CornerRadius = UDim.new(0, 10)

local title = Instance.new("TextButton")
title.Name = "Title"
title.Size = UDim2.new(1, 0, 0, 32)
title.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
title.Text = "Shrimpo's Gui"
title.TextColor3 = Color3.new(1, 1, 1)
title.TextSize = 15
title.Font = Enum.Font.GothamBold
title.Parent = frame

local button = Instance.new("TextButton")
button.Name = "AdminVisual"
button.Size = UDim2.new(0.85, 0, 0, 48)
button.Position = UDim2.new(0.075, 0, 0, 48)
button.BackgroundColor3 = Color3.fromRGB(45, 100, 180)
button.Text = "Admin (visual): OFF"
button.TextColor3 = Color3.new(1, 1, 1)
button.TextSize = 16
button.Font = Enum.Font.GothamBold
button.Parent = frame

Instance.new("UICorner", button).CornerRadius = UDim.new(0, 8)

local dragging = false
local dragStart
local startPos

title.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        dragStart = input.Position
        startPos = frame.Position
    end
end)

UIS.InputChanged:Connect(function(input)
    if dragging and (
        input.UserInputType == Enum.UserInputType.MouseMovement
        or input.UserInputType == Enum.UserInputType.Touch
    ) then
        local delta = input.Position - dragStart

        frame.Position = UDim2.new(
            startPos.X.Scale,
            startPos.X.Offset + delta.X,
            startPos.Y.Scale,
            startPos.Y.Offset + delta.Y
        )
    end
end)

UIS.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        dragging = false
    end
end)

local activated = false

button.Activated:Connect(function()
    local gameui = playerGui:FindFirstChild("Gameui")
    local admin = gameui and gameui:FindFirstChild("Admin")

    if not admin then
        warn("Admin não encontrado!")
        return
    end

    activated = not activated

    if admin:IsA("ScreenGui") then
        admin.Enabled = activated
    elseif admin:IsA("GuiObject") then
        admin.Visible = activated
    end

    button.Text = activated
        and "Admin (visual): ON"
        or "Admin (visual): OFF"

    button.BackgroundColor3 = activated
        and Color3.fromRGB(40, 150, 80)
        or Color3.fromRGB(45, 100, 180)
end)
