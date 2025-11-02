local G2L = {};

-- StarterGui.ScreenGui
G2L["1"] = Instance.new("ScreenGui", game:GetService("Players").LocalPlayer:WaitForChild("PlayerGui"));
G2L["1"]["ZIndexBehavior"] = Enum.ZIndexBehavior.Sibling;


-- StarterGui.ScreenGui.Frame
G2L["2"] = Instance.new("Frame", G2L["1"]);
G2L["2"]["BorderSizePixel"] = 0;
G2L["2"]["BackgroundColor3"] = Color3.fromRGB(81, 81, 81);
G2L["2"]["Size"] = UDim2.new(0, 693, 0, 382);
G2L["2"]["Position"] = UDim2.new(0.72518, 0, 0.63458, 0);
G2L["2"]["BorderColor3"] = Color3.fromRGB(0, 0, 0);


-- StarterGui.ScreenGui.Frame.UICorner
G2L["3"] = Instance.new("UICorner", G2L["2"]);



-- StarterGui.ScreenGui.Frame.TextLabel
G2L["4"] = Instance.new("TextLabel", G2L["2"]);
G2L["4"]["TextWrapped"] = true;
G2L["4"]["BorderSizePixel"] = 0;
G2L["4"]["TextSize"] = 14;
G2L["4"]["TextScaled"] = true;
G2L["4"]["BackgroundColor3"] = Color3.fromRGB(80, 80, 80);
G2L["4"]["FontFace"] = Font.new([[rbxasset://fonts/families/FredokaOne.json]], Enum.FontWeight.Bold, Enum.FontStyle.Normal);
G2L["4"]["TextColor3"] = Color3.fromRGB(0, 0, 0);
G2L["4"]["Size"] = UDim2.new(0, 659, 0, 50);
G2L["4"]["BorderColor3"] = Color3.fromRGB(0, 0, 0);
G2L["4"]["Text"] = [[Nightk1dd000 Gui]];
G2L["4"]["Position"] = UDim2.new(0, 0, 0.05759, 0);


-- StarterGui.ScreenGui.Frame.TextButton
G2L["5"] = Instance.new("TextButton", G2L["2"]);
G2L["5"]["TextWrapped"] = true;
G2L["5"]["BorderSizePixel"] = 0;
G2L["5"]["TextSize"] = 14;
G2L["5"]["TextScaled"] = true;
G2L["5"]["TextColor3"] = Color3.fromRGB(0, 0, 0);
G2L["5"]["BackgroundColor3"] = Color3.fromRGB(94, 94, 94);
G2L["5"]["FontFace"] = Font.new([[rbxasset://fonts/families/FredokaOne.json]], Enum.FontWeight.Bold, Enum.FontStyle.Normal);
G2L["5"]["Size"] = UDim2.new(0, 200, 0, 50);
G2L["5"]["BorderColor3"] = Color3.fromRGB(0, 0, 0);
G2L["5"]["Text"] = [[FlyWasd]];
G2L["5"]["Position"] = UDim2.new(0.03945, 0, 0.2644, 0);


-- StarterGui.ScreenGui.Frame.TextButton.UICorner
G2L["6"] = Instance.new("UICorner", G2L["5"]);



-- StarterGui.ScreenGui.Frame.TextButton.WasdFly
G2L["7"] = Instance.new("LocalScript", G2L["5"]);
G2L["7"]["Name"] = [[WasdFly]];


-- StarterGui.ScreenGui.Frame.TextButton
G2L["8"] = Instance.new("TextButton", G2L["2"]);
G2L["8"]["TextWrapped"] = true;
G2L["8"]["BorderSizePixel"] = 0;
G2L["8"]["TextSize"] = 14;
G2L["8"]["TextScaled"] = true;
G2L["8"]["TextColor3"] = Color3.fromRGB(0, 0, 0);
G2L["8"]["BackgroundColor3"] = Color3.fromRGB(94, 94, 94);
G2L["8"]["FontFace"] = Font.new([[rbxasset://fonts/families/FredokaOne.json]], Enum.FontWeight.Bold, Enum.FontStyle.Normal);
G2L["8"]["Size"] = UDim2.new(0, 200, 0, 50);
G2L["8"]["BorderColor3"] = Color3.fromRGB(0, 0, 0);
G2L["8"]["Text"] = [[Kill Self]];
G2L["8"]["Position"] = UDim2.new(0.36419, 0, 0.2644, 0);


-- StarterGui.ScreenGui.Frame.TextButton.UICorner
G2L["9"] = Instance.new("UICorner", G2L["8"]);



-- StarterGui.ScreenGui.Frame.TextButton.ResetButton
G2L["a"] = Instance.new("LocalScript", G2L["8"]);
G2L["a"]["Name"] = [[ResetButton]];


-- StarterGui.ScreenGui.Frame.TextButton
G2L["b"] = Instance.new("TextButton", G2L["2"]);
G2L["b"]["TextWrapped"] = true;
G2L["b"]["BorderSizePixel"] = 0;
G2L["b"]["TextSize"] = 14;
G2L["b"]["TextScaled"] = true;
G2L["b"]["TextColor3"] = Color3.fromRGB(0, 0, 0);
G2L["b"]["BackgroundColor3"] = Color3.fromRGB(94, 94, 94);
G2L["b"]["FontFace"] = Font.new([[rbxasset://fonts/families/FredokaOne.json]], Enum.FontWeight.Bold, Enum.FontStyle.Normal);
G2L["b"]["Size"] = UDim2.new(0, 200, 0, 50);
G2L["b"]["BorderColor3"] = Color3.fromRGB(0, 0, 0);
G2L["b"]["Text"] = [[SpeedBoost]];
G2L["b"]["Position"] = UDim2.new(0.69408, 0, 0.2644, 0);


-- StarterGui.ScreenGui.Frame.TextButton.UICorner
G2L["c"] = Instance.new("UICorner", G2L["b"]);



-- StarterGui.ScreenGui.Frame.TextButton.SpeedButton
G2L["d"] = Instance.new("LocalScript", G2L["b"]);
G2L["d"]["Name"] = [[SpeedButton]];


-- StarterGui.ScreenGui.Frame.TextButton.WasdFly
local function C_7()
local script = G2L["7"];
	--// Simple Freecam Toggle Button (Studio-safe)
	-- Place this LocalScript inside the TextButton
	
	local player = game.Players.LocalPlayer
	local camera = workspace.CurrentCamera
	local button = script.Parent
	
	local flying = false
	local speed = 50
	
	-- Create a body mover for flight
	local hrp = nil
	local bodyVelocity = nil
	
	button.Text = "Toggle Fly"
	
	button.MouseButton1Click:Connect(function()
		if not player.Character or not player.Character:FindFirstChild("HumanoidRootPart") then return end
	
		hrp = player.Character.HumanoidRootPart
	
		if not flying then
			-- Enable flight
			flying = true
			bodyVelocity = Instance.new("BodyVelocity")
			bodyVelocity.MaxForce = Vector3.new(400000, 400000, 400000)
			bodyVelocity.Velocity = Vector3.zero
			bodyVelocity.Parent = hrp
			button.Text = "Stop Fly"
		else
			-- Disable flight
			flying = false
			if bodyVelocity then bodyVelocity:Destroy() end
			button.Text = "Toggle Fly"
		end
	end)
	
	-- Movement controls (WASD)
	game:GetService("RunService").RenderStepped:Connect(function()
		if flying and hrp then
			local moveDirection = Vector3.zero
			local input = game:GetService("UserInputService")
			local cameraCFrame = camera.CFrame
	
			if input:IsKeyDown(Enum.KeyCode.W) then
				moveDirection += cameraCFrame.LookVector
			end
			if input:IsKeyDown(Enum.KeyCode.S) then
				moveDirection -= cameraCFrame.LookVector
			end
			if input:IsKeyDown(Enum.KeyCode.A) then
				moveDirection -= cameraCFrame.RightVector
			end
			if input:IsKeyDown(Enum.KeyCode.D) then
				moveDirection += cameraCFrame.RightVector
			end
			if input:IsKeyDown(Enum.KeyCode.Space) then
				moveDirection += Vector3.new(0, 1, 0)
			end
			if input:IsKeyDown(Enum.KeyCode.LeftShift) then
				moveDirection -= Vector3.new(0, 1, 0)
			end
	
			bodyVelocity.Velocity = moveDirection * speed
		end
	end)
	
end;
task.spawn(C_7);
-- StarterGui.ScreenGui.Frame.TextButton.ResetButton
local function C_a()
local script = G2L["a"];
	--// Reset Character Button
	-- Place this LocalScript inside the TextButton
	
	local button = script.Parent
	local player = game.Players.LocalPlayer
	
	button.Text = "Reset Character"
	
	button.MouseButton1Click:Connect(function()
		if player.Character and player.Character:FindFirstChild("Humanoid") then
			player.Character:BreakJoints() -- Respawns the character safely
		end
	end)
	
end;
task.spawn(C_a);
-- StarterGui.ScreenGui.Frame.TextButton.SpeedButton
local function C_d()
local script = G2L["d"];
	--// Speed Boost Button
	-- Place this LocalScript inside the TextButton
	
	local button = script.Parent
	local player = game.Players.LocalPlayer
	
	-- Change this to adjust speed values
	local normalSpeed = 16
	local boostSpeed = 50
	local boosted = false
	
	button.Text = "Speed Boost"
	
	button.MouseButton1Click:Connect(function()
		local character = player.Character or player.CharacterAdded:Wait()
		local humanoid = character:WaitForChild("Humanoid")
	
		if boosted then
			-- Reset speed
			humanoid.WalkSpeed = normalSpeed
			button.Text = "Speed Boost"
			boosted = false
		else
			-- Give speed boost
			humanoid.WalkSpeed = boostSpeed
			button.Text = "Normal Speed"
			boosted = true
		end
	end)
	
end;
task.spawn(C_d);

return G2L["1"], require;
