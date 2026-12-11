local Players = game:GetService("Players")
local RS = game:GetService("ReplicatedStorage")
local WS = game:GetService("Workspace")
local UIS = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local StarterGui = game:GetService("StarterGui")

local LP = Players.LocalPlayer or Players.PlayerAdded:Wait()
local PlayerGui = LP:WaitForChild("PlayerGui")

pcall(function()
    StarterGui:SetCore("SendNotification", {
        Title = "NEXUS",
        Text = "Loading...",
        Duration = 3
    })
end)

local isBusy = false

local function getOthers()
    local t = {}
    for _, p in ipairs(Players:GetPlayers()) do
        if p ~= LP and p.Character and p.Character:FindFirstChild("HumanoidRootPart") then
            table.insert(t, p)
        end
    end
    return t
end

local function getRoot()
    return LP.Character and LP.Character:FindFirstChild("HumanoidRootPart")
end

local function safeFire(r, ...)
    if r then
        pcall(function()
            if r:IsA("RemoteEvent") then r:FireServer(...)
            elseif r:IsA("RemoteFunction") then r:InvokeServer(...) end
        end)
    end
end

local function runKickAll()
    if isBusy then return false end
    isBusy = true
    local targets = getOthers()
    if #targets == 0 then isBusy = false return false end
    local root = getRoot()
    if not root then isBusy = false return false end

    local menuToys = RS:FindFirstChild("MenuToys")
    if not (menuToys and menuToys:FindFirstChild("SpawnToyRemoteFunction")) then
        isBusy = false
        return false
    end

    local spawnCF = root.CFrame * CFrame.new(0, 0, -6)
    safeFire(menuToys.SpawnToyRemoteFunction, "CreatureBlobman", spawnCF, Vector3.new(0, 127, 0))
    task.wait(0.7)

    local folder = WS:FindFirstChild(LP.Name .. "SpawnedInToys")
    local blob = folder and folder:FindFirstChild("CreatureBlobman")
    if not blob then
        safeFire(menuToys.SpawnToyRemoteFunction, "CreatureBlobman", spawnCF, Vector3.new(0, 127, 0))
        task.wait(0.8)
        folder = WS:FindFirstChild(LP.Name .. "SpawnedInToys")
        blob = folder and folder:FindFirstChild("CreatureBlobman")
    end
    if not blob then isBusy = false return false end

    local seat = blob:FindFirstChild("VehicleSeat")
    if seat and LP.Character then
        local hum = LP.Character:FindFirstChildOfClass("Humanoid")
        if hum then pcall(function() seat:Sit(hum) end) end
    end
    task.wait(0.4)

    local myRoot = getRoot()
    if not myRoot then isBusy = false return false end

    local grabScript = blob:FindFirstChild("BlobmanSeatAndOwnerScript")
    local leftDet = blob:FindFirstChild("LeftDetector")
    local rightDet = blob:FindFirstChild("RightDetector")

    for _, target in ipairs(targets) do
        local tRoot = target.Character and target.Character:FindFirstChild("HumanoidRootPart")
        if tRoot then
            myRoot.CFrame = tRoot.CFrame * CFrame.new(0, 0, 1)
            myRoot.AssemblyLinearVelocity = Vector3.zero
            task.wait(0.03)
            if grabScript and leftDet then
                for i = 1, 10 do
                    pcall(function()
                        grabScript.CreatureGrab:FireServer(leftDet, tRoot, leftDet.LeftWeld)
                        grabScript.CreatureRelease:FireServer(leftDet.LeftWeld)
                    end)
                    task.wait(0.02)
                end
            end
        end
    end

    myRoot.CFrame = CFrame.new(0, 50, 0)
    task.wait(0.15)

    for _, part in ipairs(blob:GetDescendants()) do
        if part:IsA("BasePart") then pcall(function() part.Anchored = true end) end
    end

    local radius = 14
    for i, target in ipairs(targets) do
        local tRoot = target.Character and target.Character:FindFirstChild("HumanoidRootPart")
        if tRoot then
            local angle = math.rad((i - 1) * (360 / #targets))
            local pos = Vector3.new(math.cos(angle) * radius, 12, math.sin(angle) * radius)
            pcall(function()
                tRoot.CFrame = CFrame.new(pos)
                tRoot.AssemblyLinearVelocity = Vector3.zero
            end)
            local bp = Instance.new("BodyPosition")
            bp.MaxForce = Vector3.new(9e9, 9e9, 9e9)
            bp.P = 5000
            bp.Position = pos
            bp.Parent = tRoot
            task.delay(2.5, function() pcall(function() bp:Destroy() end) end)
        end
    end
    task.wait(0.2)

    local grabEvents = RS:FindFirstChild("GrabEvents")
    if grabEvents then
        for _ = 1, 3 do
            for _, target in ipairs(targets) do
                local tRoot = target.Character and target.Character:FindFirstChild("HumanoidRootPart")
                if tRoot then
                    safeFire(grabEvents:FindFirstChild("SetNetworkOwner"), tRoot, CFrame.new(tRoot.Position))
                    safeFire(grabEvents:FindFirstChild("DestroyGrabLine"), tRoot)
                end
            end
            task.wait(0.1)
        end
    end

    if grabScript then
        for _, target in ipairs(targets) do
            local tRoot = target.Character and target.Character:FindFirstChild("HumanoidRootPart")
            if tRoot then
                task.spawn(function()
                    for i = 1, 5 do
                        if leftDet then pcall(function() grabScript.CreatureGrab:FireServer(leftDet, tRoot, leftDet.LeftWeld) end) end
                        if rightDet then pcall(function() grabScript.CreatureGrab:FireServer(rightDet, tRoot, rightDet.RightWeld) end) end
                        task.wait(0.03)
                    end
                end)
            end
        end
    end

    task.wait(0.5)
    for _, part in ipairs(blob:GetDescendants()) do
        if part:IsA("BasePart") then pcall(function() part.Anchored = false end) end
    end
    task.wait(1)
    isBusy = false
    return true
end

for _, v in pairs(PlayerGui:GetChildren()) do
    if v.Name == "NEXUS" then v:Destroy() end
end

local gui = Instance.new("ScreenGui")
gui.Name = "NEXUS"
gui.ResetOnSpawn = false
gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
gui.IgnoreGuiInset = true
gui.DisplayOrder = 100
gui.Parent = PlayerGui

local main = Instance.new("Frame")
main.Size = UDim2.new(0, 480, 0, 300)
main.Position = UDim2.new(0.5, -240, 0.5, -150)
main.BackgroundColor3 = Color3.fromRGB(20, 20, 25)
main.BorderSizePixel = 0
main.Parent = gui

Instance.new("UICorner", main).CornerRadius = UDim.new(0, 10)

local bg = Instance.new("ImageLabel")
bg.Size = UDim2.new(1, 0, 1, 0)
bg.BackgroundTransparency = 1
bg.Image = "rbxassetid://80855651186591"
bg.ImageTransparency = 0.7
bg.ScaleType = Enum.ScaleType.Crop
bg.Parent = main

local titleBar = Instance.new("Frame")
titleBar.Size = UDim2.new(1, 0, 0, 36)
titleBar.BackgroundColor3 = Color3.fromRGB(15, 15, 20)
titleBar.BorderSizePixel = 0
titleBar.Parent = main
Instance.new("UICorner", titleBar).CornerRadius = UDim.new(0, 10)

local titleFix = Instance.new("Frame")
titleFix.Size = UDim2.new(1, 0, 0, 10)
titleFix.Position = UDim2.new(0, 0, 1, -10)
titleFix.BackgroundColor3 = Color3.fromRGB(15, 15, 20)
titleFix.BorderSizePixel = 0
titleFix.Parent = titleBar

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, -50, 1, 0)
title.Position = UDim2.new(0, 12, 0, 0)
title.BackgroundTransparency = 1
title.Text = "NEXUS"
title.Font = Enum.Font.GothamBold
title.TextSize = 16
title.TextColor3 = Color3.fromRGB(240, 240, 245)
title.TextXAlignment = Enum.TextXAlignment.Left
title.Parent = titleBar

local closeBtn = Instance.new("TextButton")
closeBtn.Size = UDim2.new(0, 30, 0, 30)
closeBtn.Position = UDim2.new(1, -34, 0.5, -15)
closeBtn.BackgroundColor3 = Color3.fromRGB(45, 45, 55)
closeBtn.Text = "×"
closeBtn.Font = Enum.Font.GothamBold
closeBtn.TextSize = 18
closeBtn.TextColor3 = Color3.fromRGB(230, 230, 230)
closeBtn.BorderSizePixel = 0
closeBtn.Parent = titleBar
Instance.new("UICorner", closeBtn).CornerRadius = UDim.new(0, 6)

local side = Instance.new("Frame")
side.Size = UDim2.new(0, 120, 1, -36)
side.Position = UDim2.new(0, 0, 0, 36)
side.BackgroundColor3 = Color3.fromRGB(15, 15, 20)
side.BorderSizePixel = 0
side.Parent = main

local tab = Instance.new("TextButton")
tab.Size = UDim2.new(1, -10, 0, 32)
tab.Position = UDim2.new(0, 5, 0, 8)
tab.BackgroundColor3 = Color3.fromRGB(50, 110, 230)
tab.Text = "  Main"
tab.Font = Enum.Font.GothamMedium
tab.TextSize = 14
tab.TextColor3 = Color3.fromRGB(255, 255, 255)
tab.TextXAlignment = Enum.TextXAlignment.Left
tab.BorderSizePixel = 0
tab.Parent = side
Instance.new("UICorner", tab).CornerRadius = UDim.new(0, 6)

local content = Instance.new("Frame")
content.Size = UDim2.new(1, -130, 1, -50)
content.Position = UDim2.new(0, 130, 0, 44)
content.BackgroundTransparency = 1
content.Parent = main

local kickBtn = Instance.new("TextButton")
kickBtn.Size = UDim2.new(1, -16, 0, 42)
kickBtn.Position = UDim2.new(0, 8, 0, 12)
kickBtn.BackgroundColor3 = Color3.fromRGB(190, 45, 55)
kickBtn.Text = "Kick All"
kickBtn.Font = Enum.Font.GothamBold
kickBtn.TextSize = 15
kickBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
kickBtn.BorderSizePixel = 0
kickBtn.Parent = content
Instance.new("UICorner", kickBtn).CornerRadius = UDim.new(0, 7)

local status = Instance.new("TextLabel")
status.Size = UDim2.new(1, -16, 0, 22)
status.Position = UDim2.new(0, 8, 0, 64)
status.BackgroundTransparency = 1
status.Text = "Ready"
status.Font = Enum.Font.Gotham
status.TextSize = 13
status.TextColor3 = Color3.fromRGB(170, 170, 180)
status.TextXAlignment = Enum.TextXAlignment.Left
status.Parent = content

local openBtn = Instance.new("TextButton")
openBtn.Size = UDim2.new(0, 56, 0, 56)
openBtn.Position = UDim2.new(0, 18, 0.5, -28)
openBtn.BackgroundColor3 = Color3.fromRGB(15, 15, 20)
openBtn.Text = "open"
openBtn.Font = Enum.Font.GothamBold
openBtn.TextSize = 13
openBtn.TextColor3 = Color3.fromRGB(230, 230, 230)
openBtn.BorderSizePixel = 0
openBtn.Visible = false
openBtn.Parent = gui
Instance.new("UICorner", openBtn).CornerRadius = UDim.new(1, 0)

local stroke = Instance.new("UIStroke")
stroke.Color = Color3.fromRGB(70, 70, 80)
stroke.Thickness = 1.5
stroke.Parent = openBtn

local function drag(frame, handle)
    local dragging, start, startPos
    handle.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            start = input.Position
            startPos = frame.Position
            input.Changed:Connect(function()
                if input.UserInputState == Enum.UserInputState.End then dragging = false end
            end)
        end
    end)
    UIS.InputChanged:Connect(function(input)
        if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
            local delta = input.Position - start
            frame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
        end
    end)
end

drag(main, titleBar)
drag(openBtn, openBtn)

closeBtn.MouseButton1Click:Connect(function()
    main.Visible = false
    openBtn.Visible = true
end)

openBtn.MouseButton1Click:Connect(function()
    openBtn.Visible = false
    main.Visible = true
end)

kickBtn.MouseButton1Click:Connect(function()
    if isBusy then
        status.Text = "Already running..."
        status.TextColor3 = Color3.fromRGB(230, 170, 60)
        return
    end
    status.Text = "Kick All running..."
    status.TextColor3 = Color3.fromRGB(80, 210, 120)
    task.spawn(function()
        local ok = runKickAll()
        status.Text = ok and "Finished" or "Failed"
        status.TextColor3 = ok and Color3.fromRGB(80, 210, 120) or Color3.fromRGB(230, 80, 80)
        task.wait(2.5)
        status.Text = "Ready"
        status.TextColor3 = Color3.fromRGB(170, 170, 180)
    end)
end)

pcall(function()
    StarterGui:SetCore("SendNotification", {
        Title = "NEXUS",
        Text = "Loaded",
        Duration = 4
    })
end)
