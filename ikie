local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local VirtualUser = game:GetService("VirtualUser")

if game.PlaceId ~= 3623096087 then
	return
end

local LocalPlayer = Players.LocalPlayer
local rEvents = ReplicatedStorage:WaitForChild("rEvents")
local equipPetEvent = rEvents:WaitForChild("equipPetEvent")
local rebirthRemote = rEvents:WaitForChild("rebirthRemote")
local muscleEvent = LocalPlayer:WaitForChild("muscleEvent")
local leaderstats = LocalPlayer:WaitForChild("leaderstats")
local rebirthsStat = leaderstats:WaitForChild("Rebirths")
local strengthStat = leaderstats:WaitForChild("Strength")

local REBIRTH_PETS = {
	"Eclipse Devour",
	"Hydra Titanium",
	"Tribal Overlord"
}

local REP_PETS = {
	"Winter Seraph Evolved",
	"Swift Samurai"
}

local fastRebirthActive = false
local fastRepActive = false
local antiAfkActive = true
local totalRebirthsGained = 0
local lastRebirthValue = rebirthsStat.Value
local startTime = os.clock()

local function getAllOwnedPets()
	local owned = {}
	local petsFolder = LocalPlayer:FindFirstChild("petsFolder")
	if not petsFolder then
		return owned
	end
	for _, folder in ipairs(petsFolder:GetChildren()) do
		if folder:IsA("Folder") then
			for _, pet in ipairs(folder:GetChildren()) do
				if not owned[pet.Name] then
					owned[pet.Name] = {}
				end
				table.insert(owned[pet.Name], pet)
			end
		end
	end
	return owned
end

local function countOwnedPet(petName)
	local owned = getAllOwnedPets()
	return owned[petName] and #owned[petName] or 0
end

local function unequipAllPets()
	local petsFolder = LocalPlayer:FindFirstChild("petsFolder")
	if not petsFolder then
		return
	end
	for _, folder in ipairs(petsFolder:GetChildren()) do
		if folder:IsA("Folder") then
			for _, pet in ipairs(folder:GetChildren()) do
				pcall(function()
					equipPetEvent:FireServer("unequipPet", pet)
				end)
			end
		end
	end
	task.wait(0.1)
end

local function equipAvailablePets(petNames)
	unequipAllPets()
	task.wait(0.05)
	local owned = getAllOwnedPets()
	local equippedCount = 0
	for _, petName in ipairs(petNames) do
		local list = owned[petName]
		if list then
			for _, pet in ipairs(list) do
				pcall(function()
					equipPetEvent:FireServer("equipPet", pet)
				end)
				equippedCount += 1
			end
		end
	end
	return equippedCount
end

local function getBestRepPet()
	for _, petName in ipairs(REP_PETS) do
		if countOwnedPet(petName) > 0 then
			return petName
		end
	end
	return nil
end

local function getRequiredStrength()
	local req = 10000 + (5000 * rebirthsStat.Value)
	local ultimatesFolder = LocalPlayer:FindFirstChild("ultimatesFolder")
	if ultimatesFolder and ultimatesFolder:FindFirstChild("Golden Rebirth") then
		local gr = ultimatesFolder["Golden Rebirth"].Value
		req = math.floor(req * (1 - (gr * 0.1)))
	end
	return req
end

local function findMachine(machineName)
	local found = workspace:FindFirstChild("machinesFolder") and workspace.machinesFolder:FindFirstChild(machineName)
	if found then
		return found
	end
	for _, obj in ipairs(workspace:GetChildren()) do
		if obj:IsA("Folder") and obj.Name:lower():find("machines") then
			local m = obj:FindFirstChild(machineName)
			if m then
				return m
			end
		end
	end
	return nil
end

local function pressE()
	local vim = game:GetService("VirtualInputManager")
	vim:SendKeyEvent(true, Enum.KeyCode.E, false, game)
	task.wait(0.08)
	vim:SendKeyEvent(false, Enum.KeyCode.E, false, game)
end

local function formatNumber(n)
	n = math.floor(n)
	local formatted = tostring(n)
	while true do
		local k
		formatted, k = string.gsub(formatted, "^(-?%d+)(%d%d%d)", "%1,%2")
		if k == 0 then
			break
		end
	end
	return formatted
end

localPlayer.Idled:Connect(function()
	if antiAfkActive then
		VirtualUser:CaptureController()
		VirtualUser:ClickButton2(Vector2.new())
	end
end)

rebirthsStat:GetPropertyChangedSignal("Value"):Connect(function()
	local current = rebirthsStat.Value
	if current > lastRebirthValue then
		totalRebirthsGained += (current - lastRebirthValue)
	end
	lastRebirthValue = current
end)

local playerGui = LocalPlayer:WaitForChild("PlayerGui")
local oldGui = playerGui:FindFirstChild("FastRebirthTrackerGui")
if oldGui then
	oldGui:Destroy()
end

local screenGui = Instance.new("ScreenGui")
screenGui.Name = "FastRebirthTrackerGui"
screenGui.ResetOnSpawn = false
screenGui.Parent = playerGui

local glowHolder = Instance.new("Frame")
glowHolder.Size = UDim2.new(0, 298, 0, 273)
glowHolder.Position = UDim2.new(0.5, -149, 0.5, -136)
glowHolder.BackgroundColor3 = Color3.fromRGB(138, 43, 226)
glowHolder.BackgroundTransparency = 0.72
glowHolder.BorderSizePixel = 0
glowHolder.Active = true
glowHolder.Draggable = true
glowHolder.Parent = screenGui

local glowCorner = Instance.new("UICorner")
glowCorner.CornerRadius = UDim.new(0, 16)
glowCorner.Parent = glowHolder

local glowStroke = Instance.new("UIStroke")
glowStroke.Color = Color3.fromRGB(150, 0, 255)
glowStroke.Thickness = 2.5
glowStroke.Transparency = 0.25
glowStroke.Parent = glowHolder

local mainFrame = Instance.new("Frame")
mainFrame.Size = UDim2.new(0, 290, 0, 265)
mainFrame.Position = UDim2.new(0.5, -145, 0.5, -132)
mainFrame.BackgroundColor3 = Color3.fromRGB(16, 8, 26)
mainFrame.BorderSizePixel = 0
mainFrame.Parent = glowHolder

local mainCorner = Instance.new("UICorner")
mainCorner.CornerRadius = UDim.new(0, 12)
mainCorner.Parent = mainFrame

local mainGradient = Instance.new("UIGradient")
mainGradient.Color = ColorSequence.new({
	ColorSequenceKeypoint.new(0, Color3.fromRGB(34, 10, 62)),
	ColorSequenceKeypoint.new(0.5, Color3.fromRGB(18, 8, 32)),
	ColorSequenceKeypoint.new(1, Color3.fromRGB(48, 12, 86))
})
mainGradient.Rotation = 45
mainGradient.Parent = mainFrame

local mainStroke = Instance.new("UIStroke")
mainStroke.Color = Color3.fromRGB(150, 0, 255)
mainStroke.Thickness = 2
mainStroke.Parent = mainFrame

local titleLabel = Instance.new("TextLabel")
titleLabel.Size = UDim2.new(1, -20, 0, 32)
titleLabel.Position = UDim2.new(0, 10, 0, 6)
titleLabel.BackgroundTransparency = 1
titleLabel.Text = "FAST REBIRTH & GAIN TRACKER"
titleLabel.TextColor3 = Color3.fromRGB(195, 125, 255)
titleLabel.Font = Enum.Font.GothamBold
titleLabel.TextSize = 14
titleLabel.TextXAlignment = Enum.TextXAlignment.Left
titleLabel.Parent = mainFrame

local toggleBtn = Instance.new("TextButton")
toggleBtn.Size = UDim2.new(1, -20, 0, 34)
toggleBtn.Position = UDim2.new(0, 10, 0, 42)
toggleBtn.BackgroundColor3 = Color3.fromRGB(80, 0, 130)
toggleBtn.Text = "FAST REBIRTH: OFF"
toggleBtn.TextColor3 = Color3.fromRGB(245, 225, 255)
toggleBtn.Font = Enum.Font.GothamBold
toggleBtn.TextSize = 13
toggleBtn.Parent = mainFrame

local btnCorner = Instance.new("UICorner")
btnCorner.CornerRadius = UDim.new(0, 8)
btnCorner.Parent = toggleBtn

local btnStroke = Instance.new("UIStroke")
btnStroke.Color = Color3.fromRGB(150, 0, 255)
btnStroke.Thickness = 1.5
btnStroke.Parent = toggleBtn

local repBtn = Instance.new("TextButton")
repBtn.Size = UDim2.new(0.48, -12, 0, 28)
repBtn.Position = UDim2.new(0, 10, 0, 82)
repBtn.BackgroundColor3 = Color3.fromRGB(55, 12, 95)
repBtn.Text = "FAST REP: OFF"
repBtn.TextColor3 = Color3.fromRGB(235, 205, 255)
repBtn.Font = Enum.Font.GothamBold
repBtn.TextSize = 11
repBtn.Parent = mainFrame

local repCorner = Instance.new("UICorner")
repCorner.CornerRadius = UDim.new(0, 8)
repCorner.Parent = repBtn

local repStroke = Instance.new("UIStroke")
repStroke.Color = Color3.fromRGB(138, 43, 226)
repStroke.Thickness = 1.2
repStroke.Parent = repBtn

local afkBtn = Instance.new("TextButton")
afkBtn.Size = UDim2.new(0.48, -12, 0, 28)
afkBtn.Position = UDim2.new(0.52, 2, 0, 82)
afkBtn.BackgroundColor3 = Color3.fromRGB(138, 43, 226)
afkBtn.Text = "ANTI AFK: ON"
afkBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
afkBtn.Font = Enum.Font.GothamBold
afkBtn.TextSize = 11
afkBtn.Parent = mainFrame

local afkCorner = Instance.new("UICorner")
afkCorner.CornerRadius = UDim.new(0, 8)
afkCorner.Parent = afkBtn

local afkStroke = Instance.new("UIStroke")
afkStroke.Color = Color3.fromRGB(150, 0, 255)
afkStroke.Thickness = 1.2
afkStroke.Parent = afkBtn

local statsLabel = Instance.new("TextLabel")
statsLabel.Size = UDim2.new(1, -20, 0, 138)
statsLabel.Position = UDim2.new(0, 10, 0, 116)
statsLabel.BackgroundColor3 = Color3.fromRGB(24, 10, 42)
statsLabel.TextColor3 = Color3.fromRGB(230, 195, 255)
statsLabel.Font = Enum.Font.Code
statsLabel.TextSize = 12
statsLabel.TextXAlignment = Enum.TextXAlignment.Left
statsLabel.TextYAlignment = Enum.TextYAlignment.Top
statsLabel.Text = "Loading..."
statsLabel.Parent = mainFrame

local statsCorner = Instance.new("UICorner")
statsCorner.CornerRadius = UDim.new(0, 8)
statsCorner.Parent = statsLabel

local statsStroke = Instance.new("UIStroke")
statsStroke.Color = Color3.fromRGB(138, 43, 226)
statsStroke.Thickness = 1.2
statsStroke.Transparency = 0.2
statsStroke.Parent = statsLabel

local statsPadding = Instance.new("UIPadding")
statsPadding.PaddingTop = UDim.new(0, 8)
statsPadding.PaddingLeft = UDim.new(0, 8)
statsPadding.PaddingRight = UDim.new(0, 8)
statsPadding.Parent = statsLabel

task.spawn(function()
	while true do
		for i = 0, 1, 0.05 do
			local wave = math.sin(i * math.pi)
			glowHolder.BackgroundTransparency = 0.82 - (wave * 0.22)
			glowStroke.Transparency = 0.45 - (wave * 0.35)
			task.wait(0.05)
		end
	end
end)

local function setFastRebirthState(state)
	fastRebirthActive = state
	if fastRebirthActive then
		toggleBtn.Text = "FAST REBIRTH: ON"
		toggleBtn.BackgroundColor3 = Color3.fromRGB(150, 0, 255)
		task.spawn(function()
			while fastRebirthActive do
				local bestRepPet = getBestRepPet()
				if bestRepPet then
					equipAvailablePets({bestRepPet})
				end
				local machine = findMachine("Jungle Bar Lift")
				local char = LocalPlayer.Character
				local hrp = char and char:FindFirstChild("HumanoidRootPart")
				if machine and machine:FindFirstChild("interactSeat") and hrp then
					hrp.CFrame = machine.interactSeat.CFrame * CFrame.new(0, 3, 0)
					task.wait(0.35)
					pressE()
				end
				local targetStrength = getRequiredStrength()
				while fastRebirthActive and strengthStat.Value < targetStrength do
					pcall(function()
						muscleEvent:FireServer("rep")
					end)
					task.wait(0.001)
				end
				if not fastRebirthActive then
					break
				end
				if strengthStat.Value >= targetStrength then
					equipAvailablePets(REBIRTH_PETS)
					task.wait(0.2)
					pcall(function()
						rebirthRemote:InvokeServer("rebirthRequest")
					end)
					task.wait(0.15)
					local nextRepPet = getBestRepPet()
					if nextRepPet then
						equipAvailablePets({nextRepPet})
					end
				end
				task.wait(0.1)
			end
			unequipAllPets()
		end)
	else
		toggleBtn.Text = "FAST REBIRTH: OFF"
		toggleBtn.BackgroundColor3 = Color3.fromRGB(80, 0, 130)
		unequipAllPets()
	end
end

toggleBtn.MouseButton1Click:Connect(function()
	setFastRebirthState(not fastRebirthActive)
end)

repBtn.MouseButton1Click:Connect(function()
	fastRepActive = not fastRepActive
	if fastRepActive then
		repBtn.Text = "FAST REP: ON"
		repBtn.BackgroundColor3 = Color3.fromRGB(150, 0, 255)
		local bestRepPet = getBestRepPet()
		if bestRepPet then
			equipAvailablePets({bestRepPet})
		end
		task.spawn(function()
			while fastRepActive do
				pcall(function()
					muscleEvent:FireServer("rep")
				end)
				task.wait()
			end
			if not fastRebirthActive then
				unequipAllPets()
			end
		end)
	else
		repBtn.Text = "FAST REP: OFF"
		repBtn.BackgroundColor3 = Color3.fromRGB(55, 12, 95)
		if not fastRebirthActive then
			unequipAllPets()
		end
	end
end)

afkBtn.MouseButton1Click:Connect(function()
	antiAfkActive = not antiAfkActive
	if antiAfkActive then
		afkBtn.Text = "ANTI AFK: ON"
		afkBtn.BackgroundColor3 = Color3.fromRGB(138, 43, 226)
	else
		afkBtn.Text = "ANTI AFK: OFF"
		afkBtn.BackgroundColor3 = Color3.fromRGB(55, 12, 95)
	end
end)

task.spawn(function()
	while true do
		local elapsed = math.max(os.clock() - startTime, 1)
		local perSec = totalRebirthsGained / elapsed
		local perMin = perSec * 60
		local perHour = perMin * 60
		local perDay = perHour * 24
		local perWeek = perDay * 7
		local perMonth = perDay * 30
		local activeRepPet = getBestRepPet() or "None"
		statsLabel.Text = string.format(
			"Rep Pet : %s\n1 Min   : +%s\n1 Hour  : +%s\n1 Day   : +%s\n1 Week  : +%s\n1 Month : +%s",
			activeRepPet,
			formatNumber(perMin),
			formatNumber(perHour),
			formatNumber(perDay),
			formatNumber(perWeek),
			formatNumber(perMonth)
		)
		task.wait(0.5)
	end
end)
