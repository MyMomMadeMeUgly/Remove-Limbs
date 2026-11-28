-- Character Part Teleporter GUI
-- Based on your original script

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")

local player = Players.LocalPlayer
local PlayerGui = player:WaitForChild("PlayerGui")

local VOID_Y_POSITION = -5000

local hasRun = false
local selectedParts = {}

local BODY_PARTS = {
    "Head",
    "HumanoidRootPart",

    -- R6
    "Torso",
    "Left Arm",
    "Right Arm",
    "Left Leg",
    "Right Leg",

    -- R15
    "UpperTorso",
    "LowerTorso",

    "LeftUpperArm",
    "LeftLowerArm",
    "LeftHand",

    "RightUpperArm",
    "RightLowerArm",
    "RightHand",

    "LeftUpperLeg",
    "LeftLowerLeg",
    "LeftFoot",

    "RightUpperLeg",
    "RightLowerLeg",
    "RightFoot"
}

local character = player.Character or player.CharacterAdded:Wait()

-- GUI
local gui = Instance.new("ScreenGui")
gui.Name = "VoidPartSelector"
gui.ResetOnSpawn = false
gui.Parent = PlayerGui

local main = Instance.new("Frame")
main.Size = UDim2.new(0, 290, 0, 430)
main.Position = UDim2.new(0.5, -145, 0.5, -215)
main.BackgroundColor3 = Color3.fromRGB(28, 28, 34)
main.BorderSizePixel = 0
main.Parent = gui

Instance.new("UICorner", main).CornerRadius = UDim.new(0, 10)

-- Title
local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 40)
title.BackgroundColor3 = Color3.fromRGB(42, 42, 52)
title.Text = "VOID PART SELECTOR"
title.TextColor3 = Color3.new(1, 1, 1)
title.TextSize = 16
title.Font = Enum.Font.GothamBold
title.Parent = main

Instance.new("UICorner", title).CornerRadius = UDim.new(0, 10)

-- Mobile + PC dragging
local dragging = false
local dragStart
local startPosition

title.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then

        dragging = true
        dragStart = input.Position
        startPosition = main.Position
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if dragging and (
        input.UserInputType == Enum.UserInputType.MouseMovement
        or input.UserInputType == Enum.UserInputType.Touch
    ) then

        local delta = input.Position - dragStart

        main.Position = UDim2.new(
            startPosition.X.Scale,
            startPosition.X.Offset + delta.X,
            startPosition.Y.Scale,
            startPosition.Y.Offset + delta.Y
        )
    end
end)

UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        dragging = false
    end
end)

-- Scrolling list
local scrolling = Instance.new("ScrollingFrame")
scrolling.Position = UDim2.new(0, 10, 0, 50)
scrolling.Size = UDim2.new(1, -20, 0, 260)
scrolling.BackgroundColor3 = Color3.fromRGB(38, 38, 45)
scrolling.BorderSizePixel = 0
scrolling.ScrollBarThickness = 5
scrolling.CanvasSize = UDim2.new(0, 0, 0, 0)
scrolling.Parent = main

local layout = Instance.new("UIListLayout")
layout.Padding = UDim.new(0, 4)
layout.Parent = scrolling

layout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
    scrolling.CanvasSize = UDim2.new(
        0, 0, 0, layout.AbsoluteContentSize.Y + 5
    )
end)

local buttons = {}

-- Selection button
local function createButton(partName)

    local button = Instance.new("TextButton")
    button.Size = UDim2.new(1, -8, 0, 32)
    button.BackgroundColor3 = Color3.fromRGB(55, 55, 65)
    button.TextColor3 = Color3.new(1, 1, 1)
    button.TextSize = 13
    button.Font = Enum.Font.Gotham
    button.Text = "[ ]  " .. partName
    button.Parent = scrolling

    Instance.new("UICorner", button).CornerRadius = UDim.new(0, 5)

    buttons[partName] = button

    button.Activated:Connect(function()

        selectedParts[partName] = not selectedParts[partName]

        if selectedParts[partName] then
            button.Text = "[✓]  " .. partName
            button.BackgroundColor3 = Color3.fromRGB(35, 130, 80)
        else
            button.Text = "[ ]  " .. partName
            button.BackgroundColor3 = Color3.fromRGB(55, 55, 65)
        end

    end)
end

for _, name in ipairs(BODY_PARTS) do
    createButton(name)
end

-- Selection update
local function updateButton(name, state)

    selectedParts[name] = state

    local button = buttons[name]

    if button then
        button.Text = (state and "[✓]  " or "[ ]  ") .. name

        button.BackgroundColor3 = state
            and Color3.fromRGB(35, 130, 80)
            or Color3.fromRGB(55, 55, 65)
    end
end

-- Default selection
local function setDefaults()

    table.clear(selectedParts)

    for _, name in ipairs(BODY_PARTS) do

        if name ~= "HumanoidRootPart"
        and name ~= "Head"
        and name ~= "Torso" then

            updateButton(name, true)

        else
            updateButton(name, false)
        end
    end
end

-- Select all
local selectAll = Instance.new("TextButton")
selectAll.Position = UDim2.new(0, 10, 0, 320)
selectAll.Size = UDim2.new(0.48, -5, 0, 32)
selectAll.BackgroundColor3 = Color3.fromRGB(55, 100, 160)
selectAll.Text = "Select All"
selectAll.TextColor3 = Color3.new(1, 1, 1)
selectAll.Font = Enum.Font.GothamBold
selectAll.TextSize = 13
selectAll.Parent = main

Instance.new("UICorner", selectAll).CornerRadius = UDim.new(0, 5)

selectAll.Activated:Connect(function()
    for _, name in ipairs(BODY_PARTS) do
        updateButton(name, true)
    end
end)

-- Deselect all
local deselectAll = Instance.new("TextButton")
deselectAll.Position = UDim2.new(0.52, 0, 0, 320)
deselectAll.Size = UDim2.new(0.48, -10, 0, 32)
deselectAll.BackgroundColor3 = Color3.fromRGB(150, 60, 60)
deselectAll.Text = "Deselect All"
deselectAll.TextColor3 = Color3.new(1, 1, 1)
deselectAll.Font = Enum.Font.GothamBold
deselectAll.TextSize = 13
deselectAll.Parent = main

Instance.new("UICorner", deselectAll).CornerRadius = UDim.new(0, 5)

deselectAll.Activated:Connect(function()
    for _, name in ipairs(BODY_PARTS) do
        updateButton(name, false)
    end
end)

-- Teleport selected
local teleport = Instance.new("TextButton")
teleport.Position = UDim2.new(0, 10, 0, 365)
teleport.Size = UDim2.new(1, -20, 0, 45)
teleport.BackgroundColor3 = Color3.fromRGB(35, 150, 85)
teleport.Text = "TELEPORT SELECTED PARTS"
teleport.TextColor3 = Color3.new(1, 1, 1)
teleport.TextSize = 14
teleport.Font = Enum.Font.GothamBold
teleport.Parent = main

Instance.new("UICorner", teleport).CornerRadius = UDim.new(0, 6)

local function voidSelectedParts()

    if hasRun then
        teleport.Text = "ALREADY EXECUTED"
        return
    end

    character = player.Character

    if not character then
        return
    end

    hasRun = true

    local count = 0

    for partName, isSelected in pairs(selectedParts) do

        if isSelected then

            local part = character:FindFirstChild(partName)

            if part and part:IsA("BasePart") then

                part.CFrame = CFrame.new(0, VOID_Y_POSITION, 0)

                local bodyGyro = part:FindFirstChild("BodyGyro")
                if bodyGyro then
                    bodyGyro:Destroy()
                end

                local bodyPosition = part:FindFirstChild("BodyPosition")
                if bodyPosition then
                    bodyPosition:Destroy()
                end

                part.CanCollide = false
                part.Anchored = false

                count += 1
            end
        end
    end

    teleport.Text = "TELEPORTED: " .. count

end

teleport.Activated:Connect(voidSelectedParts)

-- Character respawn
player.CharacterAdded:Connect(function(newCharacter)

    character = newCharacter
    hasRun = false

    task.wait(0.5)

    setDefaults()

    teleport.Text = "TELEPORT SELECTED PARTS"

end)

-- Initial defaults
setDefaults()
