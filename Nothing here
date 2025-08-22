-- // Teleport GUI with Secret Pose by deg \\ --

local player = game.Players.LocalPlayer
local UserInputService = game:GetService("UserInputService")

-- Main GUI
local gui = Instance.new("ScreenGui")
gui.Name = "TPGui"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

-- Main Frame
local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 0, 0, 140)
frame.Position = UDim2.new(0.5, -150, 0.5, -70)
frame.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
frame.AnchorPoint = Vector2.new(0.5, 0.5)
frame.Active = true
frame.Draggable = true
frame.Parent = gui

-- Rainbow border
local stroke = Instance.new("UIStroke")
stroke.Thickness = 3
stroke.Parent = frame

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 12)
corner.Parent = frame

-- Top bar
local topBar = Instance.new("Frame")
topBar.Size = UDim2.new(1, 0, 0.2, 0)
topBar.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
topBar.Parent = frame
local topCorner = Instance.new("UICorner", topBar)
topCorner.CornerRadius = UDim.new(0, 12)

-- Close & Minimize buttons
local closeBtn = Instance.new("TextButton")
closeBtn.Size = UDim2.new(0, 30, 1, 0)
closeBtn.Position = UDim2.new(1, -35, 0, 0)
closeBtn.BackgroundTransparency = 1
closeBtn.Text = "X"
closeBtn.TextColor3 = Color3.fromRGB(255, 80, 80)
closeBtn.TextScaled = true
closeBtn.Font = Enum.Font.GothamBold
closeBtn.Parent = topBar

local minimizeBtn = Instance.new("TextButton")
minimizeBtn.Size = UDim2.new(0, 30, 1, 0)
minimizeBtn.Position = UDim2.new(1, -70, 0, 0)
minimizeBtn.BackgroundTransparency = 1
minimizeBtn.Text = "-"
minimizeBtn.TextColor3 = Color3.fromRGB(255, 255, 100)
minimizeBtn.TextScaled = true
minimizeBtn.Font = Enum.Font.GothamBold
minimizeBtn.Parent = topBar

-- Label
local label = Instance.new("TextLabel")
label.Size = UDim2.new(1, 0, 0.2, 0)
label.Position = UDim2.new(0, 0, 0.2, 0)
label.BackgroundTransparency = 1
label.Text = "Made by deg"
label.TextColor3 = Color3.fromRGB(255, 255, 255)
label.TextScaled = true
label.Font = Enum.Font.GothamBold
label.Parent = frame

-- TP Button
local tpBtn = Instance.new("TextButton")
tpBtn.Size = UDim2.new(0.8, 0, 0.2, 0)
tpBtn.Position = UDim2.new(0.1, 0, 0.4, 0)
tpBtn.BackgroundColor3 = Color3.fromRGB(200, 50, 50)
tpBtn.Text = "TP: OFF"
tpBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
tpBtn.TextScaled = true
tpBtn.Font = Enum.Font.GothamBold
tpBtn.Parent = frame
local tpCorner = Instance.new("UICorner", tpBtn)
tpCorner.CornerRadius = UDim.new(0, 8)

-- Secret Pose Button
local secretBtn = Instance.new("TextButton")
secretBtn.Size = UDim2.new(0.8, 0, 0.15, 0)
secretBtn.Position = UDim2.new(0.1, 0, 0.65, 0)
secretBtn.BackgroundColor3 = Color3.fromRGB(100, 50, 200)
secretBtn.Text = "Secret Pose"
secretBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
secretBtn.TextScaled = true
secretBtn.Font = Enum.Font.GothamBold
secretBtn.Parent = frame
local secretCorner = Instance.new("UICorner", secretBtn)
secretCorner.CornerRadius = UDim.new(0, 8)

-- Minimized bar
local miniBar = Instance.new("Frame")
miniBar.Size = UDim2.new(0, 120, 0, 30)
miniBar.Position = UDim2.new(0.5, -60, 0, -40)
miniBar.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
miniBar.Visible = false
miniBar.Parent = gui
local miniCorner = Instance.new("UICorner", miniBar)
miniCorner.CornerRadius = UDim.new(0, 8)

local miniText = Instance.new("TextButton")
miniText.Size = UDim2.new(1, 0, 1, 0)
miniText.BackgroundTransparency = 1
miniText.Text = "Open GUI"
miniText.TextColor3 = Color3.fromRGB(255, 255, 255)
miniText.TextScaled = true
miniText.Font = Enum.Font.GothamBold
miniText.Parent = miniBar

-- Confirmation popup
local blur = Instance.new("Frame")
blur.Size = UDim2.new(1, 0, 1, 0)
blur.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
blur.BackgroundTransparency = 0.4
blur.Visible = false
blur.ZIndex = 5
blur.Parent = gui

local confirmFrame = Instance.new("ImageLabel")
confirmFrame.Size = UDim2.new(0, 250, 0, 120)
confirmFrame.Position = UDim2.new(0.5, 0, 0.5, 0)
confirmFrame.AnchorPoint = Vector2.new(0.5, 0.5)
confirmFrame.BackgroundTransparency = 1
confirmFrame.Image = "rbxassetid://103151535804131"
confirmFrame.ScaleType = Enum.ScaleType.Stretch
confirmFrame.Visible = false
confirmFrame.ZIndex = 6
confirmFrame.Parent = gui

local confirmText = Instance.new("TextLabel")
confirmText.Size = UDim2.new(1, 0, 0.5, 0)
confirmText.Position = UDim2.new(0, 0, 0, 0)
confirmText.BackgroundTransparency = 1
confirmText.Text = "Are you sure?"
confirmText.TextColor3 = Color3.fromRGB(255, 255, 255)
confirmText.TextScaled = true
confirmText.Font = Enum.Font.GothamBold
confirmText.ZIndex = 7
confirmText.Parent = confirmFrame

local yesBtn = Instance.new("TextButton")
yesBtn.Size = UDim2.new(0.4, 0, 0.3, 0)
yesBtn.Position = UDim2.new(0.1, 0, 0.6, 0)
yesBtn.BackgroundColor3 = Color3.fromRGB(50, 200, 50)
yesBtn.Text = "Yes"
yesBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
yesBtn.TextScaled = true
yesBtn.Font = Enum.Font.GothamBold
yesBtn.ZIndex = 7
yesBtn.Parent = confirmFrame

local noBtn = Instance.new("TextButton")
noBtn.Size = UDim2.new(0.4, 0, 0.3, 0)
noBtn.Position = UDim2.new(0.5, 0, 0.6, 0)
noBtn.BackgroundColor3 = Color3.fromRGB(200, 50, 50)
noBtn.Text = "No"
noBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
noBtn.TextScaled = true
noBtn.Font = Enum.Font.GothamBold
noBtn.ZIndex = 7
noBtn.Parent = confirmFrame

-- Tween main frame
frame:TweenSize(UDim2.new(0, 300, 0, 140), Enum.EasingDirection.Out, Enum.EasingStyle.Quad, 0.5, true)

-- Rainbow border
task.spawn(function()
	local hue = 0
	while task.wait(0.03) do
		hue = (hue + 0.01) % 1
		stroke.Color = Color3.fromHSV(hue, 1, 1)
	end
end)

-- TP loop
local tpOn = false
local function startLoop()
	task.spawn(function()
		while tpOn and task.wait(0.1) do
			if player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
				player.Character.HumanoidRootPart.CFrame = CFrame.new(81.42, 546, 811.46)
			end
		end
	end)
end

-- TP button
tpBtn.MouseButton1Click:Connect(function()
	tpOn = not tpOn
	if tpOn then
		tpBtn.Text = "TP: ON"
		tpBtn.BackgroundColor3 = Color3.fromRGB(50, 200, 50)
		startLoop()
	else
		tpBtn.Text = "TP: OFF"
		tpBtn.BackgroundColor3 = Color3.fromRGB(200, 50, 50)
	end
end)

-- Secret Pose button (Oniman-style)
local poseTrack
local colors = {
	Color3.fromRGB(255, 0, 0),
	Color3.fromRGB(0, 255, 0),
	Color3.fromRGB(0, 0, 255),
	Color3.fromRGB(255, 255, 0),
	Color3.fromRGB(255, 0, 255),
	Color3.fromRGB(0, 255, 255)
}

secretBtn.MouseButton1Click:Connect(function()
	local char = player.Character or player.CharacterAdded:Wait()
	local humanoid = char:WaitForChild("Humanoid")
	local animator = humanoid:FindFirstChildOfClass("Animator") or Instance.new("Animator", humanoid)
	local animationId = "rbxassetid://81636895937131"

	if not poseTrack or not poseTrack.IsPlaying then
		-- Load & play animation
		local anim = Instance.new("Animation")
		anim.AnimationId = animationId
		poseTrack = animator:LoadAnimation(anim)
		poseTrack.Looped = true
		poseTrack.Priority = Enum.AnimationPriority.Action
		poseTrack:Play(0, 99)
		poseTrack:AdjustSpeed(0) -- freezes animation

		-- Toggle text and color
		secretBtn.Text = "ONIMAN"
		spawn(function()
			while poseTrack and poseTrack.IsPlaying do
				secretBtn.Text = (secretBtn.Text == "ONIMAN") and "oniman" or "ONIMAN"
				secretBtn.BackgroundColor3 = colors[math.random(1, #colors)]
				wait(0.3)
			end
			-- Reset
			secretBtn.BackgroundColor3 = Color3.fromRGB(100, 50, 200)
			secretBtn.Text = "Secret Pose"
		end)
	else
		-- Stop animation
		poseTrack:Stop(0)
		poseTrack:Destroy()
		poseTrack = nil
		secretBtn.Text = "Secret Pose"
		secretBtn.BackgroundColor3 = Color3.fromRGB(100, 50, 200)
	end
end)

-- Close (confirmation)
closeBtn.MouseButton1Click:Connect(function()
	blur.Visible = true
	confirmFrame.Visible = true
end)

yesBtn.MouseButton1Click:Connect(function()
	gui:Destroy()
end)

noBtn.MouseButton1Click:Connect(function()
	blur.Visible = false
	confirmFrame.Visible = false
end)

-- Minimize
minimizeBtn.MouseButton1Click:Connect(function()
	frame:TweenPosition(UDim2.new(0.5, -150, 0, -200), Enum.EasingDirection.Out, Enum.EasingStyle.Quad, 0.4, true, function()
		frame.Visible = false
		miniBar.Visible = true
		miniBar:TweenPosition(UDim2.new(0.5, -60, 0, 10), Enum.EasingDirection.Out, Enum.EasingStyle.Quad, 0.4, true)
	end)
end)

miniText.MouseButton1Click:Connect(function()
	miniBar.Visible = false
	frame.Visible = true
	frame:TweenPosition(UDim2.new(0.5, -150, 0.5, -70), Enum.EasingDirection.Out, Enum.EasingStyle.Quad, 0.4, true)
end)

-- Hotkey to hide/show GUI (H)
UserInputService.InputBegan:Connect(function(input, gameProcessed)
	if gameProcessed then return end
	if input.KeyCode == Enum.KeyCode.H then
		gui.Enabled = not gui.Enabled
	end
end)
