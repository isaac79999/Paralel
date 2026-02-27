local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

local player = Players.LocalPlayer
local char = player.Character or player.CharacterAdded:Wait()
local humanoid = char:WaitForChild("Humanoid")
local root = char:WaitForChild("HumanoidRootPart")

--------------------------------------------------
-- SALVAR POSIÇÃO
--------------------------------------------------

local originalCFrame = root.CFrame

--------------------------------------------------
-- PEGAR ASSENTO
--------------------------------------------------

local seat

pcall(function()
	seat = workspace:GetChildren()[1826]:GetChildren()[7]
end)

if not seat or not seat:IsA("Seat") and not seat:IsA("VehicleSeat") then
	pcall(function()
		seat = workspace:GetChildren()[3297].Seat
	end)
end

--------------------------------------------------
-- FORÇAR SENTAR
--------------------------------------------------

local function forceSit(seatPart)
	humanoid.Sit = false
	task.wait(0.2)

	root.CFrame = seatPart.CFrame * CFrame.new(0, 2.5, 0)

	for i = 1, 10 do
		humanoid:ChangeState(Enum.HumanoidStateType.Seated)
		seatPart:Sit(humanoid)
		task.wait(0.3)

		if seatPart.Occupant == humanoid then
			return true
		end
	end

	return false
end

if seat and (seat:IsA("Seat") or seat:IsA("VehicleSeat")) then
	if forceSit(seat) then
		task.wait(1)
		root.CFrame = originalCFrame
	end
end

--------------------------------------------------
-- UI
--------------------------------------------------

local gui = Instance.new("ScreenGui", player.PlayerGui)
gui.Name = "MiniFlyUI"

local frame = Instance.new("Frame", gui)
frame.Size = UDim2.new(0,120,0,160)
frame.Position = UDim2.new(0.8,0,0.6,0)
frame.BackgroundColor3 = Color3.fromRGB(30,30,30)
frame.BorderSizePixel = 0
frame.Active = true
frame.Draggable = true

local speedBox = Instance.new("TextBox", frame)
speedBox.Size = UDim2.new(1, -10, 0, 40)
speedBox.Position = UDim2.new(0,5,0,5)
speedBox.PlaceholderText = "Velocidade"
speedBox.Text = "5"
speedBox.TextColor3 = Color3.new(1,1,1)
speedBox.BackgroundColor3 = Color3.fromRGB(50,50,50)

local upButton = Instance.new("TextButton", frame)
upButton.Size = UDim2.new(1,-10,0,40)
upButton.Position = UDim2.new(0,5,0,55)
upButton.Text = "⬆"
upButton.BackgroundColor3 = Color3.fromRGB(70,70,70)
upButton.TextScaled = true

local downButton = Instance.new("TextButton", frame)
downButton.Size = UDim2.new(1,-10,0,40)
downButton.Position = UDim2.new(0,5,0,105)
downButton.Text = "⬇"
downButton.BackgroundColor3 = Color3.fromRGB(70,70,70)
downButton.TextScaled = true

--------------------------------------------------
-- SISTEMA DE SUBIR / DESCER
--------------------------------------------------

local movingUp = false
local movingDown = false

upButton.MouseButton1Down:Connect(function()
	movingUp = true
end)

upButton.MouseButton1Up:Connect(function()
	movingUp = false
end)

downButton.MouseButton1Down:Connect(function()
	movingDown = true
end)

downButton.MouseButton1Up:Connect(function()
	movingDown = false
end)

--------------------------------------------------
-- MOVIMENTO COMPLETO (SUBIR / DESCER / ANDAR)
--------------------------------------------------

RunService.RenderStepped:Connect(function(deltaTime)
	
	local speed = tonumber(speedBox.Text) or 5
	
	-- ANDAR (mini teleportizinhos)
	local moveDir = humanoid.MoveDirection
	if moveDir.Magnitude > 0 then
		root.CFrame = root.CFrame + (moveDir * speed * deltaTime * 60)
	end
	
	-- SUBIR
	if movingUp then
		root.CFrame = root.CFrame + Vector3.new(0, speed * deltaTime * 60, 0)
	end
	
	-- DESCER
	if movingDown then
		root.CFrame = root.CFrame - Vector3.new(0, speed * deltaTime * 60, 0)
	end
	
end)
