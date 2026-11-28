```lua
-- Character Part Teleporter GUI
-- R6 / R15 Automatic Detection
-- Mobile + PC Support

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")

local player = Players.LocalPlayer
local PlayerGui = player:WaitForChild("PlayerGui")

local VOID_Y_POSITION = -5000

local hasRun = false
local selectedParts = {}
local buttons = {}
local character
local currentRig

local BODY_PARTS = {
    R6 = {
        "Head",
        "HumanoidRootPart",
        "Torso",
        "Left Arm",
        "Right Arm",
        "Left Leg",
        "Right Leg"
    },

    R15 = {
        "Head",
        "HumanoidRootPart",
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
}

-- Detect rig
local function detectRig(char)
    local humanoid = char:WaitForChild("Humanoid")

    if humanoid.RigType == Enum.HumanoidRigType.R6 then
        return "R6"
    elseif humanoid.RigType == Enum.HumanoidRigType.R15 then
        return "R15"
    end

    return nil
end

character = player.Character or player.CharacterAdded:Wait()
currentRig = detectRig(character)

-- GUI
local gui = Instance.new("ScreenGui")
gui.Name = "VoidPartSelector"
gui.ResetOnSpawn = false
gui.Parent = PlayerGui

-- Main frame
local main = Instance.new("Frame")
main.Size = UDim2.new(0, 290, 0, 430)
main.Position = UDim2.new(0.5, -145, 0.5, -215)
main.BackgroundColor3 = Color3.fromRGB(28, 28, 34)
main.BorderSizePixel = 0
main.Parent = gui

Instance.new("UICorner", main).CornerRadius = UDim.new(0, 10)

-- Title
local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, -40, 0, 40)
title.BackgroundColor3 = Color3.fromRGB(42, 42, 52)
title.Text = "VOID PART SELECTOR"
title.TextColor3 = Color3.new(1, 1, 1)
title.TextSize = 16
title.Font = Enum.Font.GothamBold
title.Parent = main

Instance.new("UICorner", title).CornerRadius = UDim.new(0, 10)

-- Close button
local closeButton = Instance.new("TextButton")
closeButton.Size = UDim2.new(0, 40, 0, 40)
closeButton.Position = UDim2.new(1, -40, 0, 0)
closeButton.BackgroundColor3 = Color3.fromRGB(170, 55, 55)
closeButton.Text = "X"
closeButton.TextColor3 = Color3.new(1, 1, 1)
closeButton.TextSize = 17
closeButton.Font = Enum.Font.GothamBold
closeButton.Parent = main

Instance.new("UICorner", closeButton).CornerRadius = UDim.new(0, 8)

-- Reopen button
local reopenButton = Instance.new("TextButton")
reopenButton.Size = UDim2.new(0, 110, 0, 38)
reopenButton.Position = UDim2.new(0, 15, 0.5, -19)
reopenButton.BackgroundColor3 = Color3.fromRGB(45, 110, 180)
reopenButton.Text = "OPEN GUI"
reopenButton.TextColor3 = Color3.new(1, 1, 1)
reopenButton.TextSize = 14
reopenButton.Font = Enum.Font.GothamBold
reopenButton.Visible = false
reopenButton.Parent = gui

Instance.new("UICorner", reopenButton).CornerRadius = UDim.new(0, 8)

closeButton.Activated:Connect(function()
    main.Visible = false
    reopenButton.Visible = true
end)

reopenButton.Activated:Connect(function()
    main.Visible = true
    reopenButton.Visible = false
end)

-- Draggable main GUI
local function makeDraggable(frame, dragObject)
    local dragging = false
    local dragStart
    local startPosition

    dragObject.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then

            dragging = true
            dragStart = input.Position
            startPosition = frame.Position
        end
    end)

    UserInputService.InputChanged:Connect(function(input)
        if dragging and (
            input.UserInputType == Enum.UserInputType.MouseMovement
            or input.UserInputType == Enum.UserInputType.Touch
        ) then

            local delta = input.Position - dragStart

            frame.Position = UDim2.new(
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
end

makeDraggable(main, title)
makeDraggable(reopenButton, reopenButton)

-- Scrolling list
local scrolling = Instance.new("ScrollingFrame")
scrolling.Position = UDim2.new(0, 10, 0, 50)
scrolling.Size = UDim2.new(1, -20, 0, 260)
scrolling.BackgroundColor3 = Color3.fromRGB(38, 38, 45)
scrolling.BorderSizePixel = 0
scrolling.ScrollBarThickness = 5
scrolling.CanvasSize = UDim2.new(0, 0, 0, 0)
scrolling.Parent = main

Instance.new("UICorner", scrolling).CornerRadius = UDim.new(0, 6)

local layout = Instance.new("UIListLayout")
layout.Padding = UDim.new(0, 4)
layout.Parent = scrolling

layout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
    scrolling.CanvasSize = UDim2.new(
        0, 0, 0, layout.AbsoluteContentSize.Y + 5
    )
end)

-- Clear old buttons
local function clearButtons()
    for _, button in pairs(buttons) do
        button:Destroy()
    end

    table.clear(buttons)
    table.clear(selectedParts)
end

-- Create part button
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

-- Update selection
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

-- Rig-specific part generation
local function generateParts(char)

    currentRig = detectRig(char)

    clearButtons()

    if not currentRig then
        return
    end

    local availableParts = BODY_PARTS[currentRig]

    for _, partName in ipairs(availableParts) do

        local part = char:FindFirstChild(partName)

        if part and part:IsA("BasePart") then
            createButton(partName)
        end
    end

    -- Default selection
    for name, button in pairs(buttons) do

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
    for name in pairs(buttons) do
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

selectAll.Activated:Connect(function()
    for name in pairs(buttons) do
        updateButton(name, true)
    end
end)

deselectAll.Activated:Connect(function()
    for name in pairs(buttons) do
        updateButton(name, false)
    end
end)

-- Teleport button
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

-- Original teleport behavior
local function voidSelectedParts()

    if hasRun then
        teleport.Text = "ALREADY EXECUTED"
        return
    end

    character = player.Character

    if not character then
        return
    end

    -- Recheck rig before execution
    local detectedRig = detectRig(character)

    if detectedRig ~= currentRig then
        teleport.Text = "RIG CHANGED - RELOAD"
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

-- Respawn handling
player.CharacterAdded:Connect(function(newCharacter)

    character = newCharacter
    hasRun = false

    task.wait(0.5)

    generateParts(newCharacter)

    teleport.Text = "TELEPORT SELECTED PARTS"

end)

-- Initial setup
generateParts(character)
```
