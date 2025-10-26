-- 🔥 Aimbot + ESP + FOV | Solara Ready
-- By XZS & Copilot

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local Camera = workspace.CurrentCamera
local LocalPlayer = Players.LocalPlayer

local AimPart = "Head"
local AimRadius = 150
local Smoothing = 0.2
local AimKey = Enum.UserInputType.MouseButton2

-- FOV Circle
local fovCircle = Drawing.new("Circle")
fovCircle.Color = Color3.fromRGB(0, 255, 0)
fovCircle.Thickness = 1
fovCircle.Radius = AimRadius
fovCircle.Filled = false
fovCircle.Transparency = 0.5

RunService.RenderStepped:Connect(function()
    local mousePos = UserInputService:GetMouseLocation()
    fovCircle.Position = Vector2.new(mousePos.X, mousePos.Y)
end)

-- ESP Storage
local espObjects = {}

local function createESP(player)
    local box = Drawing.new("Square")
    box.Color = Color3.fromRGB(255, 0, 0)
    box.Thickness = 1
    box.Filled = false
    box.Transparency = 1

    local nameTag = Drawing.new("Text")
    nameTag.Color = Color3.fromRGB(255, 255, 255)
    nameTag.Size = 14
    nameTag.Center = true
    nameTag.Outline = true

    espObjects[player] = {box = box, nameTag = nameTag}
end

local function removeESP(player)
    if espObjects[player] then
        espObjects[player].box:Remove()
        espObjects[player].nameTag:Remove()
        espObjects[player] = nil
    end
end

-- Track players
for _, player in pairs(Players:GetPlayers()) do
    if player ~= LocalPlayer then
        createESP(player)
    end
end

Players.PlayerAdded:Connect(function(player)
    if player ~= LocalPlayer then
        createESP(player)
    end
end)

Players.PlayerRemoving:Connect(function(player)
    removeESP(player)
end)

-- ESP Render
RunService.RenderStepped:Connect(function()
    for player, drawings in pairs(espObjects) do
        if player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
            local pos, onScreen = Camera:WorldToViewportPoint(player.Character.HumanoidRootPart.Position)
            if onScreen then
                local size = 50
                drawings.box.Size = Vector2.new(size, size * 2)
                drawings.box.Position = Vector2.new(pos.X - size / 2, pos.Y - size)
                drawings.box.Visible = true

                drawings.nameTag.Position = Vector2.new(pos.X, pos.Y - size - 15)
                drawings.nameTag.Text = player.Name
                drawings.nameTag.Visible = true
            else
                drawings.box.Visible = false
                drawings.nameTag.Visible = false
            end
        else
            drawings.box.Visible = false
            drawings.nameTag.Visible = false
        end
    end
end)

-- Aimbot Logic
local function getClosestTarget()
    local closest = nil
    local shortestDistance = AimRadius
    local mousePos = UserInputService:GetMouseLocation()

    for _, player in pairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and player.Character and player.Character:FindFirstChild(AimPart) then
            local part = player.Character[AimPart]
            local screenPos, onScreen = Camera:WorldToViewportPoint(part.Position)
            if onScreen then
                local distance = (Vector2.new(screenPos.X, screenPos.Y) - mousePos).Magnitude
                if distance < shortestDistance then
                    shortestDistance = distance
                    closest = part
                end
            end
        end
    end

    return closest
end

RunService.RenderStepped:Connect(function()
    if UserInputService:IsMouseButtonPressed(AimKey) then
        local target = getClosestTarget()
        if target then
            local direction = (target.Position - Camera.CFrame.Position).Unit
            local newCFrame = CFrame.new(Camera.CFrame.Position, Camera.CFrame.Position + direction)
            Camera.CFrame = Camera.CFrame:Lerp(newCFrame, Smoothing)
        end
    end
end)
