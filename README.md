local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")
local camera = workspace.CurrentCamera

-- Remove GUI antiga
if playerGui:FindFirstChild("TeleportGui") then
	playerGui:FindFirstChild("TeleportGui"):Destroy()
end

-- Criar ScreenGui
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "TeleportGui"
screenGui.ResetOnSpawn = false
screenGui.Parent = playerGui

-- Frame da interface
local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 220, 0, 100)
frame.Position = UDim2.new(0.5, -110, 0.4, 0)
frame.BackgroundColor3 = Color3.fromRGB(45, 45, 70)
frame.BackgroundTransparency = 0.15
frame.BorderSizePixel = 0
frame.AnchorPoint = Vector2.new(0.5, 0.5)
frame.Active = true
frame.Draggable = true
frame.Parent = screenGui

local corner = Instance.new("UICorner", frame)
corner.CornerRadius = UDim.new(0, 10)

-- Título
local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 25)
title.Position = UDim2.new(0, 0, 0, 0)
title.BackgroundTransparency = 1
title.Text = "💨 ML HUB 2 Dash"
title.TextColor3 = Color3.fromRGB(255, 255, 255)
title.Font = Enum.Font.GothamBold
title.TextSize = 17
title.Parent = frame

-- Botão 2 Dash
local dashButton = Instance.new("TextButton")
dashButton.Size = UDim2.new(0.85, 0, 0, 35)
dashButton.Position = UDim2.new(0.075, 0, 0.45, 0)
dashButton.Text = "2 Dash"
dashButton.TextColor3 = Color3.fromRGB(255, 255, 255)
dashButton.BackgroundColor3 = Color3.fromRGB(170, 60, 255)
dashButton.Font = Enum.Font.GothamSemibold
dashButton.TextSize = 16
dashButton.AutoButtonColor = true
dashButton.Parent = frame

local dashCorner = Instance.new("UICorner", dashButton)
dashCorner.CornerRadius = UDim.new(0, 8)

-- Função de 2 Dash com velocidade 65
local function twoDash()
	local character = player.Character or player.CharacterAdded:Wait()
	local root = character:FindFirstChild("HumanoidRootPart")
	if not root then return end

	for i = 1, 2 do
		local dir = camera.CFrame.LookVector
		local dashVelocity = Vector3.new(dir.X, 0, dir.Z).Unit * 65
		root.Velocity = dashVelocity
		wait(0.15)
	end
end

-- Conectar o botão
dashButton.MouseButton1Click:Connect(twoDash)
